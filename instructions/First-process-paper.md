# Обновленное техническое задание: Telegram-бот для управления пользователями с системой вознаграждений и автооткликов на вакансии

## 🎯 Полное описание пользовательских сценариев (User Stories)

### 👤 **User Story 1: Регистрация через Telegram бота**

**Как новый пользователь, я хочу зарегистрироваться через Telegram бота, чтобы получить доступ к системе вознаграждений.**

**Сценарий:**
1. Пользователь находит бота @VacancyHelperBot в Telegram
2. Нажимает "Start" → бот приветствует и показывает условия
3. Бот предлагает подписаться на каналы партнеров (3-5 каналов друзей)
4. Пользователь подписывается на все каналы → возвращается к боту
5. Бот проверяет подписки через Telegram API
6. После успешной проверки → регистрация завершена, начисляется 10 баллов
7. Бот показывает текущий уровень (1 уровень = 0-49 баллов)

**Технические детали:**
```go
// Domain Events
type UserRegisteredEvent struct {
    UserID       UserID
    TelegramID   int64
    Username     string
    RegisteredAt time.Time
}

type ChannelSubscribedEvent struct {
    UserID     UserID
    ChannelID  string
    PointsAwarded int
}

// Бизнес-логика регистрации
func (s *UserService) RegisterViaTelegram(ctx context.Context, cmd RegisterTelegramCommand) error {
    // Проверяем, не зарегистрирован ли уже пользователь
    if exists, _ := s.userRepo.ExistsByTelegramID(ctx, cmd.TelegramID); exists {
        return domain.ErrUserAlreadyExists
    }
    
    // Создаем пользователя
    user := domain.NewTelegramUser(cmd.TelegramID, cmd.Username, cmd.FirstName, cmd.LastName)
    
    // Сохраняем пользователя
    if err := s.userRepo.Save(ctx, user); err != nil {
        return err
    }
    
    // Проверяем подписки на каналы
    channels := s.getPartnerChannels()
    totalPoints := 0
    
    for _, channel := range channels {
        isSubscribed, err := s.telegramService.CheckSubscription(cmd.TelegramID, channel.ID)
        if err != nil {
            continue // Пропускаем ошибки проверки
        }
        
        if isSubscribed {
            // Начисляем баллы за подписку
            points := s.calculatePointsForChannel(channel)
            s.pointService.AwardPoints(ctx, user.ID, points, 
                fmt.Sprintf("subscribe_%s", channel.Name))
            totalPoints += points
            
            // Публикуем событие
            s.eventPublisher.Publish(ChannelSubscribedEvent{
                UserID: user.ID,
                ChannelID: channel.ID,
                PointsAwarded: points,
            })
        }
    }
    
    // Бонус за регистрацию
    s.pointService.AwardPoints(ctx, user.ID, 10, "registration_bonus")
    
    // Определяем начальный уровень
    user.Level = s.calculateLevel(totalPoints + 10)
    s.userRepo.UpdateLevel(ctx, user.ID, user.Level)
    
    return nil
}
```

### 📊 **User Story 2: Система уровней и комментариев**

**Как пользователь, я хочу повышать уровень через комментирование каналов, чтобы получить доступ к расширенному функционалу.**

**Уровни системы:**
- **Уровень 1:** 0-49 баллов → базовые функции
- **Уровень 2:** 50-149 баллов → автоотклик на 5 вакансий/день
- **Уровень 3:** 150-299 баллов → автоотклик на 10 вакансий/день  
- **Уровень 4:** 300+ баллов → автоотклик на 30 вакансий/день

**Сценарий комментирования:**
1. Пользователь пишет боту: "/comment"
2. Бот показывает список каналов, где можно оставить комментарий
3. Пользователь выбирает канал → получает задание (например, "Оставьте комментарий под последним постом")
4. Пользователь оставляет комментарий → возвращается к боту
5. Бот просит ссылку на комментарий или проверяет автоматически
6. После проверки → начисляется 20 баллов
7. Если достигнут новый уровень → бот поздравляет и открывает новые функции

**Технические детали:**
```go
// Система уровней
type LevelSystem struct {
    levels []LevelConfig
}

type LevelConfig struct {
    Level     int
    MinPoints int
    MaxPoints int
    Features  []string
    DailyAutoApplyLimit int
}

var DefaultLevels = []LevelConfig{
    {Level: 1, MinPoints: 0, MaxPoints: 49, Features: []string{"vacancy_search"}, DailyAutoApplyLimit: 0},
    {Level: 2, MinPoints: 50, MaxPoints: 149, Features: []string{"vacancy_search", "auto_apply_5"}, DailyAutoApplyLimit: 5},
    {Level: 3, MinPoints: 150, MaxPoints: 299, Features: []string{"vacancy_search", "auto_apply_10"}, DailyAutoApplyLimit: 10},
    {Level: 4, MinPoints: 300, MaxPoints: 10000, Features: []string{"vacancy_search", "auto_apply_30"}, DailyAutoApplyLimit: 30},
}

// Сервис комментариев
type CommentService struct {
    telegramService TelegramService
    pointService    PointService
    userRepo        UserRepository
    rateLimiter     RateLimiter
}

func (s *CommentService) ProcessCommentTask(ctx context.Context, userID UserID, channelID string, commentURL string) error {
    user, err := s.userRepo.GetByID(ctx, userID)
    if err != nil {
        return err
    }
    
    // Проверяем лимиты (1 комментарий в день на канал)
    key := fmt.Sprintf("comment:%s:%s:%s", userID, channelID, time.Now().Format("2006-01-02"))
    if allowed, _ := s.rateLimiter.Check(ctx, key, 1, 24*time.Hour); !allowed {
        return domain.ErrDailyLimitExceeded
    }
    
    // Проверяем валидность комментария
    isValid, err := s.telegramService.VerifyComment(user.TelegramID, channelID, commentURL)
    if err != nil || !isValid {
        return domain.ErrInvalidComment
    }
    
    // Начисляем баллы
    points := 20
    if err := s.pointService.AwardPoints(ctx, userID, points, "channel_comment"); err != nil {
        return err
    }
    
    // Проверяем повышение уровня
    newLevel := s.calculateLevel(user.Points + points)
    if newLevel > user.Level {
        s.userRepo.UpdateLevel(ctx, userID, newLevel)
        
        // Публикуем событие повышения уровня
        s.eventPublisher.Publish(LevelUpEvent{
            UserID: userID,
            OldLevel: user.Level,
            NewLevel: newLevel,
            UnlockedFeatures: s.getLevelFeatures(newLevel),
        })
    }
    
    return nil
}
```

### 💼 **User Story 3: Интеграция с HH.ru и автоотклики**

**Как пользователь, я хочу настроить автоотклики на вакансии через HH.ru API.**

**Сценарий:**
1. Пользователь достигает 2 уровня (50+ баллов)
2. Бот открывает команду "/setup_hh"
3. Пользователь вводит логин и пароль от HH.ru
4. Бот сохраняет credentials безопасно (шифрование)
5. Пользователь настраивает параметры поиска:
   - Ключевые слова (Golang, Python, etc.)
   - Регион (Москва, СПб, удаленка)
   - Опыт работы (1-3 года, 3-6 лет)
   - Зарплатные ожидания
6. Бот начинает мониторинг новых вакансий
7. При нахождении подходящих вакансий → автоотклик в пределах дневного лимита

**Технические детали:**
```go
// HH.ru интеграция
type HHIntegrationService struct {
    hhClient        HHClient
    credentialRepo  CredentialRepository
    vacancyRepo     VacancyRepository
    userRepo        UserRepository
    encryptor       Encryptor
}

type SearchConfig struct {
    Keywords    []string
    Regions     []string
    Experience  string
    SalaryFrom  int
    SalaryTo    int
    Industries  []string
}

func (s *HHIntegrationService) SetupHHAccount(ctx context.Context, userID UserID, login, password string, config SearchConfig) error {
    // Шифруем credentials
    encryptedLogin, err := s.encryptor.Encrypt(login)
    if err != nil {
        return err
    }
    encryptedPassword, err := s.encryptor.Encrypt(password)
    if err != nil {
        return err
    }
    
    // Проверяем валидность аккаунта HH.ru
    isValid, err := s.hhClient.VerifyCredentials(login, password)
    if err != nil || !isValid {
        return domain.ErrInvalidHHCredentials
    }
    
    // Сохраняем настройки
    hhConfig := domain.HHConfig{
        UserID:     userID,
        Login:      encryptedLogin,
        Password:   encryptedPassword,
        SearchConfig: config,
        IsActive:   true,
    }
    
    return s.credentialRepo.SaveHHConfig(ctx, hhConfig)
}

// Сервис автооткликов
type AutoApplyService struct {
    hhService       HHService
    vacancyMatcher  VacancyMatcher
    applicationRepo ApplicationRepository
    rateLimiter     RateLimiter
}

func (s *AutoApplyService) ProcessDailyApplications(ctx context.Context) error {
    users, err := s.userRepo.GetUsersWithAutoApply(ctx)
    if err != nil {
        return err
    }
    
    for _, user := range users {
        // Проверяем дневной лимит
        dailyKey := fmt.Sprintf("auto_apply:%s:%s", user.ID, time.Now().Format("2006-01-02"))
        appliedToday, _ := s.applicationRepo.GetTodayApplicationCount(ctx, user.ID)
        
        if appliedToday >= user.DailyAutoApplyLimit {
            continue // Лимит исчерпан
        }
        
        // Получаем новые вакансии
        vacancies, err := s.hhService.SearchVacancies(ctx, user.HHConfig.SearchConfig)
        if err != nil {
            continue // Пропускаем пользователя при ошибке
        }
        
        // Фильтруем вакансии
        suitableVacancies := s.vacancyMatcher.FilterSuitable(vacancies, user.HHConfig.SearchConfig)
        
        // Отправляем отклики (в пределах лимита)
        remainingLimit := user.DailyAutoApplyLimit - appliedToday
        vacanciesToApply := suitableVacancies[:min(remainingLimit, len(suitableVacancies))]
        
        for _, vacancy := range vacanciesToApply {
            success, err := s.hhService.SendApplication(ctx, user.HHConfig, vacancy)
            if err != nil {
                continue // Логируем ошибку, но продолжаем
            }
            
            if success {
                s.applicationRepo.SaveApplication(ctx, domain.Application{
                    UserID:    user.ID,
                    VacancyID: vacancy.ID,
                    AppliedAt: time.Now(),
                    Status:    "sent",
                })
            }
        }
    }
    
    return nil
}
```

## 🛠 **Технологический стек (обновленный)**

### Основные технологии:
- **Telegram Bot:** `github.com/go-telegram-bot-api/telegram-bot-api/v5`
- **Web Framework:** `github.com/gofiber/fiber/v2` (для API админки)
- **Database:** PostgreSQL + `github.com/jackc/pgx/v5`
- **Migrations:** `github.com/golang-migrate/migrate/v4`
- **Caching:** Redis + `github.com/redis/go-redis/v9`
- **HTTP Client:** `github.com/go-resty/resty/v2` (для HH.ru API)
- **HTML Parsing:** `github.com/PuerkitoBio/goquery` (парсинг HH.ru)
- **Encryption:** `golang.org/x/crypto/bcrypt` + `crypto/aes`
- **Testing:** `github.com/stretchr/testify`

### Специфические библиотеки для Telegram:
```go
import (
    tgbotapi "github.com/go-telegram-bot-api/telegram-bot-api/v5"
    "github.com/patrickmn/go-cache" // для кэширования сессий
    "github.com/robfig/cron/v3"    // для планировщика задач
)
```

## 🏗 **Архитектура системы**

### Структура проекта:
```
telegram-vacancy-bot/
├── cmd/
│   ├── bot/
│   │   └── main.go
│   └── scheduler/
│       └── main.go
├── internal/
│   ├── core/
│   │   ├── domain/
│   │   │   ├── user.go
│   │   │   ├── vacancy.go
│   │   │   ├── level.go
│   │   │   └── events.go
│   │   ├── ports/
│   │   └── services/
│   ├── handlers/
│   │   └── telegram/
│   │       ├── bot.go
│   │       ├── commands/
│   │       │   ├── start.go
│   │       │   ├── comment.go
│   │       │   ├── setup_hh.go
│   │       │   └── vacancy.go
│   │       └── middleware/
│   ├── services/
│   │   ├── user_service.go
│   │   ├── level_service.go
│   │   ├── hh_service.go
│   │   ├── auto_apply_service.go
│   │   └── telegram_service.go
│   ├── repository/
│   │   ├── postgres/
│   │   └── redis/
│   └── pkg/
│       ├── telegram/
│       ├── hh/
│       ├── security/
│       └── scheduler/
├── migrations/
├── config/
└── docker-compose.yml
```

## 🔧 **Технические детали реализации**

### 1. **Безопасное хранение credentials HH.ru**
```go
// Шифрование credentials
type CredentialManager struct {
    encryptionKey []byte
}

func (m *CredentialManager) EncryptHHCredentials(login, password string) (EncryptedCredentials, error) {
    // Генерируем salt
    salt := make([]byte, 16)
    rand.Read(salt)
    
    // Шифруем с использованием AES-GCM
    block, err := aes.NewCipher(m.encryptionKey)
    if err != nil {
        return EncryptedCredentials{}, err
    }
    
    gcm, err := cipher.NewGCM(block)
    if err != nil {
        return EncryptedCredentials{}, err
    }
    
    nonce := make([]byte, gcm.NonceSize())
    rand.Read(nonce)
    
    plaintext := fmt.Sprintf("%s:%s", login, password)
    ciphertext := gcm.Seal(nonce, nonce, []byte(plaintext), nil)
    
    return EncryptedCredentials{
        Data: ciphertext,
        Salt: salt,
    }, nil
}
```

### 2. **Планировщик автооткликов**
```go
// Cron-задачи для автоматического поиска и откликов
type Scheduler struct {
    cron        *cron.Cron
    autoApplySvc *AutoApplyService
    hhService   *HHService
}

func (s *Scheduler) Start() {
    // Проверка новых вакансий каждые 30 минут
    s.cron.AddFunc("*/30 * * * *", s.checkNewVacancies)
    
    // Автоотклики каждый час (9:00-18:00 по будням)
    s.cron.AddFunc("0 9-18 * * 1-5", s.processAutoApplications)
    
    // Очистка старых данных каждый день
    s.cron.AddFunc("0 2 * * *", s.cleanupOldData)
    
    s.cron.Start()
}

func (s *Scheduler) checkNewVacancies() {
    ctx := context.Background()
    users, err := s.autoApplySvc.GetActiveUsers(ctx)
    if err != nil {
        return
    }
    
    for _, user := range users {
        // Проверяем новые вакансии для каждого пользователя
        newVacancies, err := s.hhService.SearchNewVacancies(ctx, user.HHConfig)
        if err != nil {
            continue
        }
        
        // Отправляем уведомление в Telegram о новых вакансиях
        s.notifyUserAboutNewVacancies(user, newVacancies)
    }
}
```

### 3. **Система уведомлений в Telegram**
```go
// Менеджер уведомлений
type NotificationManager struct {
    bot        *tgbotapi.BotAPI
    userRepo   UserRepository
    template   *template.Template
}

func (m *NotificationManager) SendLevelUpNotification(userID UserID, oldLevel, newLevel int) error {
    user, err := m.userRepo.GetByID(context.Background(), userID)
    if err != nil {
        return err
    }
    
    message := fmt.Sprintf(
        "🎉 Поздравляем! Вы достигли %d уровня!\n\n" +
        "Разблокированы новые функции:\n%s",
        newLevel,
        strings.Join(m.getLevelFeatures(newLevel), "\n"),
    )
    
    msg := tgbotapi.NewMessage(user.TelegramID, message)
    msg.ParseMode = "HTML"
    
    // Добавляем кнопки для новых функций
    keyboard := m.createLevelUpKeyboard(newLevel)
    msg.ReplyMarkup = keyboard
    
    _, err = m.bot.Send(msg)
    return err
}

func (m *NotificationManager) SendVacancyNotification(userID UserID, vacancies []Vacancy) error {
    user, err := m.userRepo.GetByID(context.Background(), userID)
    if err != nil {
        return err
    }
    
    for i, vacancy := range vacancies {
        message := fmt.Sprintf(
            "🏢 <b>%s</b>\n💼 %s\n💰 %s\n📍 %s\n\n%s",
            escapeHTML(vacancy.Company),
            escapeHTML(vacancy.Title),
            vacancy.Salary,
            vacancy.Location,
            vacancy.URL,
        )
        
        msg := tgbotapi.NewMessage(user.TelegramID, message)
        msg.ParseMode = "HTML"
        
        // Добавляем кнопку для быстрого отклика
        if user.Level >= 2 {
            keyboard := tgbotapi.NewInlineKeyboardMarkup(
                tgbotapi.NewInlineKeyboardRow(
                    tgbotapi.NewInlineKeyboardButtonData("🤖 Автоотклик", 
                        fmt.Sprintf("auto_apply:%s", vacancy.ID)),
                ),
            )
            msg.ReplyMarkup = keyboard
        }
        
        _, err = m.bot.Send(msg)
        if err != nil {
            return err
        }
        
        // Задержка между сообщениями
        if i < len(vacancies)-1 {
            time.Sleep(1 * time.Second)
        }
    }
    
    return nil
}
```

## 📊 **База данных (обновленная схема)**

```sql
-- Пользователи и уровни
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    telegram_id BIGINT UNIQUE NOT NULL,
    username VARCHAR(100),
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    points INTEGER DEFAULT 0 CHECK (points >= 0),
    level INTEGER DEFAULT 1 CHECK (level >= 1),
    daily_auto_apply_limit INTEGER DEFAULT 0,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Подписки на каналы
CREATE TABLE channel_subscriptions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    channel_id VARCHAR(100) NOT NULL,
    channel_name VARCHAR(200),
    points_awarded INTEGER NOT NULL,
    subscribed_at TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(user_id, channel_id)
);

-- Комментарии (для системы баллов)
CREATE TABLE channel_comments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    channel_id VARCHAR(100) NOT NULL,
    comment_url TEXT NOT NULL,
    points_awarded INTEGER DEFAULT 20,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    created_date DATE DEFAULT CURRENT_DATE
);

-- Настройки HH.ru (шифрованные)
CREATE TABLE hh_configs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID UNIQUE REFERENCES users(id) ON DELETE CASCADE,
    encrypted_login BYTEA NOT NULL,
    encrypted_password BYTEA NOT NULL,
    search_config JSONB NOT NULL DEFAULT '{}',
    is_active BOOLEAN DEFAULT true,
    last_checked TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Автоотклики
CREATE TABLE auto_applications (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    vacancy_id VARCHAR(100) NOT NULL,
    vacancy_title VARCHAR(500) NOT NULL,
    company_name VARCHAR(200) NOT NULL,
    applied_at TIMESTAMPTZ DEFAULT NOW(),
    applied_date DATE DEFAULT CURRENT_DATE,
    status VARCHAR(50) DEFAULT 'sent',
    response_data JSONB
);

-- Индексы для оптимизации
CREATE INDEX idx_users_telegram_id ON users(telegram_id);
CREATE INDEX idx_users_level_points ON users(level, points DESC);
CREATE INDEX idx_auto_applications_user_date ON auto_applications(user_id, applied_date);
CREATE INDEX idx_channel_comments_user_date ON channel_comments(user_id, created_date);
```

## 🚀 **Деплой и мониторинг**

### Docker Compose:
```yaml
version: '3.8'
services:
  telegram-bot:
    build: 
      context: .
      dockerfile: Dockerfile.bot
    environment:
      - TELEGRAM_BOT_TOKEN=${TELEGRAM_TOKEN}
      - DATABASE_URL=postgres://user:pass@db:5432/vacancy_bot
      - REDIS_URL=redis://redis:6379
      - ENCRYPTION_KEY=${ENCRYPTION_KEY}
    depends_on:
      - db
      - redis
    restart: unless-stopped

  scheduler:
    build:
      context: .
      dockerfile: Dockerfile.scheduler
    environment:
      - DATABASE_URL=postgres://user:pass@db:5432/vacancy_bot
      - REDIS_URL=redis://redis:6379
    depends_on:
      - db
      - redis
    restart: unless-stopped

  db:
    image: postgres:15
    environment:
      - POSTGRES_DB=vacancy_bot
      - POSTGRES_USER=user
      - POSTGRES_PASSWORD=pass
    volumes:
      - postgres_data:/var/lib/postgresql/data
    restart: unless-stopped

  redis:
    image: redis:7-alpine
    volumes:
      - redis_data:/data
    restart: unless-stopped

volumes:
  postgres_data:
  redis_data:
```

Это обновленное ТЗ полностью переработано под Telegram-бота с системой уровней, комментированием каналов и автооткликами на вакансии через HH.ru API.
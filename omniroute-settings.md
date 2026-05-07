# OmniRoute - Полные настройки

**Дата сохранения:** 2026-05-07
**Пароль админа:** 1111
**URL дашборда:** http://localhost:20128
**API Base:** http://localhost:20128/v1

---

## 🔑 Аутентификация

| Настройка | Значение |
|-----------|-----------|
| Пароль | 1111 (bcrypt hash в БД) |
| requireLogin | true |
| setupComplete | true |
| JWT_SECRET | сохранен в БД (secrets|jwtSecret) |
| API_KEY_SECRET | сохранен в БД (secrets|apiKeySecret) |

---

## 🤖 Провайдеры (provider_connections)

| ID | Провайдер | Имя | Активен | Статус | API Key |
|----|-----------|-----|---------|--------|---------|
| 010205a9-4a00-4b43-9338-1f58ef51ec3b | kiro | animal.cober1 | ✅ | active | sk-1a1488a068d5f248-0dc661-0ce2c2f1 |
| 1cdf5710-6cbc-4698-962b-56fb20eea716 | kiro | animal.cober | ✅ | active | sk-1a1488a068d5f248-0dc661-0ce2c2f1 |
| 7d157b91-254c-404a-9a4b-225a8aa1f09b | kiro | animal.cober1 ? | ✅ | active | sk-1a1488a068d5f248-0dc661-0ce2c2f1 |
| (new) | kiro | ana23stasis | ✅ | active | sk-1a1488a068d5f248-0dc661-0ce2c2f1 |
| 27a78e84-50b1-4125-a25c-f0978b2e04be | pollinations | Cober | ✅ | untested | (без ключа) |

---

## 🔌 API Keys

| Имя | API Key | Создан |
|------|---------|--------|
| Cober new | sk-1a1488a068d5f248-0dc661-0ce2c2f1 | 2026-05-07 |
| Claude Code | sk-1a1488a068d5f248-0dc661-0ce2c2f1 | 2026-05-07 |

---

## ⚙️ Настройки (key_value)

### Compression
| Ключ | Значение |
|------|-----------|
| compression|enabled | false |
| compression|defaultMode | "off" |
| compression|autoTriggerTokens | 0 |
| compression|cacheMinutes | 5 |
| compression|preserveSystemPrompt | true |
| compression|comboOverrides | {} |
| compression|cavemanConfig | {"enabled":true,"compressRoles":["user"],"skipRules":[],"minMessageLength":50,"preservePatterns":[]} |

### Database Settings
| Ключ | Значение |
|------|-----------|
| databaseSettings|a2aEvents | 30 |
| databaseSettings|aggregationEnabled | false |
| databaseSettings|alwaysPreserveClientCache | "auto" |
| databaseSettings|autoBackupEnabled | false |
| databaseSettings|autoBackupFrequency | "never" |
| databaseSettings|autoCleanupEnabled | true |
| databaseSettings|autoVacuumMode | "INCREMENTAL" |
| databaseSettings|cacheSize | 10000 |
| databaseSettings|callLogPipelineEnabled | true |
| databaseSettings|callLogs | 90 |
| databaseSettings|compressionAnalytics | 30 |
| databaseSettings|detailedLogsEnabled | true |
| databaseSettings|granularity | "daily" |
| databaseSettings|keepLastNBackups | 3 |
| databaseSettings|maxDetailSizeKb | 500 |
| databaseSettings|mcpAudit | 30 |
| databaseSettings|memoryEntries | 180 |
| databaseSettings|mmapSize | 268435456 |
| databaseSettings|pageSize | 4096 |
| databaseSettings|promptCacheEnabled | true |
| databaseSettings|promptCacheStrategy | "auto" |
| databaseSettings|quotaSnapshots | 90 |
| databaseSettings|rawDataRetentionDays | 7 |
| databaseSettings|ringBufferSize | 1000 |
| databaseSettings|scheduledVacuum | "weekly" |
| databaseSettings|semanticCacheEnabled | true |
| databaseSettings|semanticCacheMaxSize | 100 |
| databaseSettings|semanticCacheTTL | 1800000 |
| databaseSettings|usageHistory | 365 |

### Model Aliases
| Ключ | Значение |
|------|-----------|
| modelAliases|gemini-3-flash-preview | "antigravity/gemini-3-flash-preview" |
| modelAliases|gemini-3-pro-high | "antigravity/gemini-3-pro-preview" |
| modelAliases|gemini-3-pro-low | "antigravity/gemini-3.1-pro-low" |
| modelAliases|gemini-3-pro-preview | "antigravity/gemini-3-pro-preview" |
| modelAliases|gemini-3.1-pro-preview | "antigravity/gemini-3-pro-preview" |
| modelAliases|gemini-3.1-pro-preview-customtools | "antigravity/gemini-3-pro-preview" |

### Settings
| Ключ | Значение |
|------|-----------|
| settings|call_log_pipeline_enabled | 0 |
| settings|password | (bcrypt hash) |
| settings|provider_limits_auto_sync_last_run | "2026-05-07T11:36:45.058Z" |
| settings|requireLogin | true |
| settings|setupComplete | true |

---

## 📦 База данных

**Путь к БД:** `~/.omniroute/storage.sqlite`
**Размер:** динамический
**Backup папка:** `~/.omniroute/db_backups/`

### Основные таблицы:
- `provider_connections` - провайдеры
- `api_keys` - API ключи
- `key_value` - настройки
- `combos` - комбинации моделей
- `call_logs` - логи вызовов
- `usage_history` - история использования

---

## 🚀 Быстрый старт

### Запуск OmniRoute:
```bash
/opt/homebrew/bin/omniroute
```

### Проверка статуса:
```bash
curl http://localhost:20128/api/health
```

### Вход с паролем:
```bash
curl -X POST http://localhost:20128/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"password":"1111"}'
```

### Тест API:
```bash
curl http://localhost:20128/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer sk-1a1488a068d5f248-0dc661-0ce2c2f1" \
  -d '{"model":"pollinations/gemini","messages":[{"role":"user","content":"Привет!"}],"max_tokens":100}'
```

---

## 📝 Примечания

1. **Pollinations** работает без API ключа (бесплатно)
2. **Kiro** требует валидный API ключ
3. Для обновления токенов зайдите в дашборд: http://localhost:20128 → Providers
4. Файл БД можно бэкапить: `~/.omniroute/storage.sqlite`

---

**Сохранено:** 2026-05-07 14:50
**Версия OmniRoute:** latest (обновлено 2026-05-07)

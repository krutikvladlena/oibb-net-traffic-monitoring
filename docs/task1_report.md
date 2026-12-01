# Задание 1 — Анализ и улучшение

## 1.1. Обнаружение DDoS-атак (пакеты в секунду)

**Метод:** `NetworkTrafficAnalyzer.detect_ddos_attacks()`  
**Логика:** группировка пакетов по `(source_ip, second)`, сравнение с порогом `anomaly_patterns['ddos_attack']['threshold'] = 1000 pps`.  
**Демонстрация:** в генератор добавлен всплеск 2000 пакетов/сек с `10.0.0.66`.  
**Результат:** событие `DDOS_ATTACK` уровня `CRITICAL` — в консоли и в журнале аудита.

## 1.2. Журнал аудита (Audit Log)

**Класс:** `AuditLogger`  
**Формат:** JSON-строки; каждая содержит `prev_hash` предыдущей записи; хеш = `SHA256(prev_hash + payload)`.  
**Соответствие:** ISO 27001 (A.12.4 — logging), PCI DSS (Req. 10), 152-ФЗ (ст. 19).  
**Проверка:** пересчёт цепочки → `Целостность журнала: ✅ OK`.

## 1.3. Оповещения в Telegram/Slack

**Класс:** `NotificationService`  
**Каналы:** Telegram Bot API (`sendMessage`), Slack Incoming Webhook.  
**Политика:** отправка только для `HIGH` и `CRITICAL` — защита от спама.  
**Без токенов:** «сухой» режим — печать `[NOTIFY] ...` в консоль.  
**Секреты:** через переменные окружения (`TG_TOKEN`, `TG_CHAT_ID`, `SLACK_WEBHOOK`) или Colab Secrets.
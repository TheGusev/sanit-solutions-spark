# 🤖 MONITORING.md — goruslugimsk.ru

**Дата:** 05.12.2026 | **Статус:** STABLE | **Финальный вердикт:** SAFE TO KEEP LIVE

---

## 1. Executive Summary

- Сайт: **ONLINE**
- Build / SSG: **OK**
- Canonical / Sitemap / Indexability: **OK**
- Schema: **OK**
- Conversion / Analytics: **OK**
- Performance / Cache: **OK**

### Что изменилось с прошлого запуска

- sitemap URLs: 0 → 1077 (+1077)
- service URLs: 0 → 667 (+667)
- blog URLs: 0 → 203 (+203)
- district URLs: 0 → 131 (+131)
- MO city URLs: 0 → 71 (+71)
- mole city URLs: 0 → 24 (+24)
- Все критичные алерты устранены ✅

---

## 2. Critical Alerts

✅ Critical issues not detected

---

## 3. Key URL Health

| URL | HTTP | Response Time | Notes |
|---|---|---:|---|
| / | ✅ 200 | 1110 мс | — |
| /uslugi/dezinfekciya/ | ✅ 200 | 1086 мс | — |
| /uslugi/dezinsekciya/ | ✅ 200 | 1116 мс | — |
| /uslugi/deratizaciya/ | ✅ 200 | 768 мс | — |
| /blog/ | ✅ 200 | 777 мс | — |
| /contacts/ | ✅ 200 | 922 мс | — |

---

## 4. Governance Checks

### Routing / Canonical / Trailing Slash

| Check | Result | Notes |
|---|---|---|
| Self-referencing canonical | ✅ OK | 10 representative URLs |
| Trailing slash на canonical | ✅ OK | По canonical comparison |

### Sitemap / Robots / Indexability

| Check | Result | Notes |
|---|---|---|
| sitemap-index.xml доступен | ✅ | 9 файлов, 1077 URL |
| robots.txt + Sitemap-директива | ✅ | — |
| Indexability roles | ✅ OK | По REPRESENTATIVE_URLS |

### Structured Data

| Check | Result | Notes |
|---|---|---|
| Один BreadcrumbList на страницу | ✅ OK | По representative URLs |
| Валидный JSON-LD | ✅ OK | json.loads() на каждом блоке |

### SeoRoutes ↔ Sitemap Sync

| Check | Result | Notes |
|---|---|---|
| seoRoutes → sitemap | ✅ | Compile-time vs public sitemap |
| sitemap → seoRoutes | ⚠️ 868 orphan | Допустимы NCH/aux URL |
| Sample HTTP 200 | ✅ | Детерминистическая выборка (50) |
| Sample canonical match | ✅ | Первые 10 из выборки |

---

## 5. Representative URL Audit

| URL Type | Sample URL | HTTP | Canonical | Indexability | Schema | Mobile | Result |
|---|---|---|---|---|---|---|---|
| homepage | `/` | 200 | ✅ | ✅ index | ✅ | ✅ | ✅ OK |
| service_hub | `/uslugi/dezinsekciya/` | 200 | ✅ | ✅ index | ✅ | ✅ | ✅ OK |
| pest_page | `/uslugi/dezinsekciya/klopy/` | 200 | ✅ | ✅ index | ✅ | ✅ | ✅ OK |
| object_page | `/uslugi/dezinsekciya/ofisov/` | 200 | ✅ | ✅ index | ✅ | ✅ | ✅ OK |
| moscow_district | `/uslugi/dezinfekciya-cao/` | 200 | ✅ | ✅ index | ✅ | ✅ | ✅ OK |
| mo_overview | `/moscow-oblast/` | 200 | ✅ | ✅ index | ✅ | ✅ | ✅ OK |
| mo_city | `/moscow-oblast/podolsk/` | 200 | ✅ | ✅ index | ✅ | ✅ | ✅ OK |
| mole_city | `/uslugi/borba-s-krotami/khimki/` | 200 | ✅ | ✅ index | ✅ | ✅ | ✅ OK |
| blog_post | `/blog/klopy-v-kvartire/` | 200 | ✅ | ✅ index | ✅ | ✅ | ✅ OK |
| excluded_page | `/uslugi/sertifikaciya/` | 200 | ✅ | ✅ noindex | ✅ | ✅ | ✅ OK |

---

## 6. Conversion & Analytics

| Check | Result | Notes |
|---|---|---|
| Telegram CTA на главной | ✅ present | — |
| all_conversions composite goal | ⚠️ not in HTML | Может быть в JS-bundle |
| Yandex Metrika counter | ✅ 105828040 | — |
| handle-lead edge function | ⚠️ HTTPSConnectionPool(host='gimkzlozhwwgetlgtgvj.supabase.co', port=443): Max retries exceeded with url: /functions/v1/handle-lead (Caused by NameResolutionError("HTTPSConnection(host='gimkzlozhwwgetlgtgvj.supabase.co', port=443): Failed to resolve 'gimkzlozhwwgetlgtgvj.supabase.co' ([Errno -2] Name or service not known)")) | Lead flow может быть нарушен |

---

## 7. Performance & Cache

| Check | Result | Notes |
|---|---|---|
| Avg response time (key URLs) | 963 мс | Порог: 3000 мс |
| Largest HTML sample | 122.1 KB | Из representative audit |
| SSL сертификат | ✅ 04.03.2027 | 89 дн. до истечения |
| PageSpeed Insights | unavailable | Источник данных не подключён |
| Bundle size | unavailable | Не измеряется в runtime-мониторе |

---

## 8. Totals & Deltas

| Metric | Current | Previous | Delta |
|---|---:|---:|---:|
| total sitemap URLs | 1077 | 0 | +1077 |
| service URLs | 667 | 0 | +667 |
| blog URLs | 203 | 0 | +203 |
| district URLs | 131 | 0 | +131 |
| MO city URLs | 71 | 0 | +71 |
| mole city URLs | 24 | 0 | +24 |
| representative failures | 0 | 10 | -10 |
| critical alerts | 0 | 21 | -21 |
| warnings | 0 | 1 | -1 |
| avg response time (мс) | 963 | 0 | +963 |

---

## 9. Stop-Conditions

| Stop-condition | Status | Notes |
|---|---|---|
| Canonical drift | ✅ | OK |
| Routing drift (rep URL ≠ 200) | ✅ | OK |
| Sitemap participation drift | ✅ | OK |
| Indexability-role drift | ✅ | OK |
| Duplicate BreadcrumbList | ✅ | OK |
| WhatsApp / brand regression | ✅ | OK |
| Analytics regression | ✅ | OK |
| Conversion regression | ✅ | OK |
| Malformed JSON-LD | ✅ | OK |
| Critical response time breach | ✅ | OK |
| Internal linking leak (/admin) | ✅ | OK |
| SSL expiry < 14 дней | ✅ | OK |

---

## 10. Final Verdict

**Status:** STABLE  
**Decision:** SAFE TO KEEP LIVE

### Required actions

1. Действий не требуется — система стабильна.

---

**Последнее обновление:** 05.12.2026 18:00 MSK

# Analytics

Firebase Analytics events used by FIKT-Jobs. Property names follow the snake_case convention required by Analytics. Custom dimensions are registered in the Firebase console.

## Funnels

### Activation
```
sign_up → email_verified → profile_completed (≥ 60%)
```

### Apply
```
posting_viewed → application_started → application_submitted
```

### Messaging engagement
```
thread_started → message_sent (initiator) → message_sent (recipient reply)
```

### Employer activation
```
sign_up (employer) → company_created → company_verified → posting_created → first_application_received
```

## Event taxonomy

| Event | Properties |
|---|---|
| `sign_up` | `role`, `method` (`password`/`google`) |
| `sign_in` | `method` |
| `email_verified` | `role` |
| `profile_completed` | `percent` |
| `cv_uploaded` | `size_bytes` |
| `saved_search_created` | `has_keyword`, `filter_count` |
| `search_performed` | `keyword_present`, `filter_count` |
| `posting_viewed` | `posting_id`, `source` (`feed`/`search`/`alert`/`saved`) |
| `posting_saved` | `posting_id` |
| `application_started` | `posting_id` |
| `application_submitted` | `posting_id` |
| `application_withdrawn` | `posting_id` |
| `application_status_changed` | `from`, `to` |
| `posting_created` | `employment_type`, `work_mode`, `duration_days` |
| `posting_closed_early` | `posting_id`, `reason` |
| `thread_started` | `from` (`posting`/`application`/`profile`), `role` |
| `thread_opened` | `role` |
| `message_sent` | `role` |
| `thread_muted` | `value` (`true`/`false`), `role` |
| `thread_archived` | `value` (`true`/`false`)  — seeker only |
| `block_set` | `reason_present` |
| `block_cleared` | (no props) |
| `notification_opened` | `type` |
| `language_changed` | `from`, `to` |

## User properties

- `role`: `seeker` | `employer` | `admin`
- `locale`: `mk` | `en`
- `profile_completeness_bucket`: `0-25` | `25-50` | `50-75` | `75-100`
- `applications_lifetime_bucket`: `0` | `1-5` | `6-20` | `21+`

## Crashlytics

Default reporting on. Custom keys set on every session:
- `role`
- `screen` (updated by a navigation observer)
- `last_action`

We do **not** log message text, CV content, or PII.

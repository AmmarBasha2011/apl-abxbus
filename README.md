Last updated: 2026-12-07

# مكتبة abxbus للغة APL

مكتبة abxbus للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `abxbus`.

## التثبيت

```
عمار مكتبة تحميل abxbus
```

أو من داخل مشروعك:

```apl
استورد abxbus
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `abxbus`، فلازم تكون متسطبة:

```
pip install abxbus
```

## الكلمات اللي بتضيفها

**236 عنصراً عربياً** (الدوال: 211، الثوابت: 25).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `ابكسبوس_أساس_يفينت_أساس_يفينت` | `abxbus.base_event.BaseEvent` | دالة |
| `ابكسبوس_أساس_يفينت_أساس_يفينت_انتظار` | `abxbus.base_event.BaseEvent.wait` | دالة |
| `ابكسبوس_أساس_يفينت_أساس_يفينت_موديل_بوست_ينيت` | `abxbus.base_event.BaseEvent.model_post_init` | دالة |
| `ابكسبوس_أساس_يفينت_أساس_يفينت_موديل_فاليدات` | `abxbus.base_event.BaseEvent.model_validate` | دالة |
| `ابكسبوس_أساس_يفينت_أساس_يفينت_نو` | `abxbus.base_event.BaseEvent.now` | دالة |
| `ابكسبوس_أساس_يفينت_أساس_يفينت_يفينت_بيلود` | `abxbus.base_event.BaseEvent.event_payload` | دالة |
| `ابكسبوس_أساس_يفينت_أساس_يفينت_يفينت_ريسولتس_قائمة` | `abxbus.base_event.BaseEvent.event_results_list` | دالة |
| `ابكسبوس_أساس_يفينت_أساس_يفينت_يفينت_ريسيت` | `abxbus.base_event.BaseEvent.event_reset` | دالة |
| `ابكسبوس_أساس_يفينت_أساس_يفينت_يفينت_سجل_تري` | `abxbus.base_event.BaseEvent.event_log_tree` | دالة |
| `ابكسبوس_أساس_يفينت_أساس_يفينت_يفينت_سجل_ساف_سوماري` | `abxbus.base_event.BaseEvent.event_log_safe_summary` | دالة |
| `ابكسبوس_أساس_يفينت_أساس_يفينت_يفينت_نتيجة` | `abxbus.base_event.BaseEvent.event_result` | دالة |
| `ابكسبوس_أساس_يفينت_أساس_يفينت_يفينت_نتيجة_حدّث` | `abxbus.base_event.BaseEvent.event_result_update` | دالة |
| `ابكسبوس_أساس_يفينت_أساس_يفينت_يفينت_نتيجة_نوع_سيرياليزير` | `abxbus.base_event.BaseEvent.event_result_type_serializer` | دالة |
| `ابكسبوس_أساس_يفينت_أساس_يفينت_يميت` | `abxbus.base_event.BaseEvent.emit` | دالة |
| `ابكسبوس_أساس_يفينت_اتر_اسم_الويد_عند_يفينت` | `abxbus.base_event.attr_name_allowed_on_event` | دالة |
| `ابكسبوس_أساس_يفينت_فاليدات_بيثون_يد_نص` | `abxbus.base_event.validate_python_id_str` | دالة |
| `ابكسبوس_أساس_يفينت_فاليدات_ويد_نص` | `abxbus.base_event.validate_uuid_str` | دالة |
| `ابكسبوس_أساس_يفينت_فاليدات_يفينت_اسم` | `abxbus.base_event.validate_event_name` | دالة |
| `ابكسبوس_أساس_يفينت_فاليدات_يفينت_مسار_ينتري_نص` | `abxbus.base_event.validate_event_path_entry_str` | دالة |
| `ابكسبوس_أساس_يفينت_يفينت_ريسولتس_قاموس` | `abxbus.base_event.EventResultsDict` | دالة |
| `ابكسبوس_أساس_يفينت_يفينت_ستاتوس` | `abxbus.base_event.EventStatus` | دالة |
| `ابكسبوس_أساس_يفينت_يفينت_كونكورينسي_نمط` | `abxbus.base_event.EventConcurrencyMode` | دالة |
| `ابكسبوس_أساس_يفينت_يفينت_نتيجة` | `abxbus.base_event.EventResult` | دالة |
| `ابكسبوس_أساس_يفينت_يفينت_نتيجة_أي` | `abxbus.base_event.EventResult[Any]` | دالة |
| `ابكسبوس_أساس_يفينت_يفينت_نتيجة_أي_موديل_بوست_ينيت` | `abxbus.base_event.EventResult[Any].model_post_init` | دالة |
| `ابكسبوس_أساس_يفينت_يفينت_نتيجة_حدّث` | `abxbus.base_event.EventResult.update` | دالة |
| `ابكسبوس_أساس_يفينت_يفينت_نتيجة_سجل_تري` | `abxbus.base_event.EventResult.log_tree` | دالة |
| `ابكسبوس_أساس_يفينت_يفينت_نتيجة_شغّل_هاندلير` | `abxbus.base_event.EventResult.run_handler` | دالة |
| `ابكسبوس_أساس_يفينت_يفينت_نتيجة_كونستروكت_بيندينج_هاندلير_نتيجة` | `abxbus.base_event.EventResult.construct_pending_handler_result` | دالة |
| `ابكسبوس_أساس_يفينت_يفينت_نتيجة_موديل_بوست_ينيت` | `abxbus.base_event.EventResult.model_post_init` | دالة |
| `ابكسبوس_أساس_يفينت_يفينت_هاندلير_كومبليتيون_نمط` | `abxbus.base_event.EventHandlerCompletionMode` | دالة |
| `ابكسبوس_أساس_يفينت_يفينت_هاندلير_كونكورينسي_نمط` | `abxbus.base_event.EventHandlerConcurrencyMode` | دالة |
| `ابكسبوس_إعادة_محاولة_إعادة_محاولة` | `abxbus.retry.retry` | دالة |
| `ابكسبوس_إعادة_محاولة_إعادة_محاولة_تأخير` | `abxbus.retry.retry_delay` | دالة |
| `ابكسبوس_إعادة_محاولة_ينسبيكت_يساويتابل` | `abxbus.retry.inspect_isawaitable` | دالة |
| `ابكسبوس_بريدج_بوستجريس_بوستجريس_يفينت_بريدج` | `abxbus.bridge_postgres.PostgresEventBridge` | دالة |
| `ابكسبوس_بريدج_بوستجريس_بوستجريس_يفينت_بريدج_أغلق` | `abxbus.bridge_postgres.PostgresEventBridge.close` | دالة |
| `ابكسبوس_بريدج_بوستجريس_بوستجريس_يفينت_بريدج_بدء` | `abxbus.bridge_postgres.PostgresEventBridge.start` | دالة |
| `ابكسبوس_بريدج_بوستجريس_بوستجريس_يفينت_بريدج_ديسباتش` | `abxbus.bridge_postgres.PostgresEventBridge.dispatch` | دالة |
| `ابكسبوس_بريدج_بوستجريس_بوستجريس_يفينت_بريدج_عند` | `abxbus.bridge_postgres.PostgresEventBridge.on` | دالة |
| `ابكسبوس_بريدج_بوستجريس_بوستجريس_يفينت_بريدج_يميت` | `abxbus.bridge_postgres.PostgresEventBridge.emit` | دالة |
| `ابكسبوس_بريدج_تاتشيون_تاتشيون_يفينت_بريدج` | `abxbus.bridge_tachyon.TachyonEventBridge` | دالة |
| `ابكسبوس_بريدج_تاتشيون_تاتشيون_يفينت_بريدج_أغلق` | `abxbus.bridge_tachyon.TachyonEventBridge.close` | دالة |
| `ابكسبوس_بريدج_تاتشيون_تاتشيون_يفينت_بريدج_بدء` | `abxbus.bridge_tachyon.TachyonEventBridge.start` | دالة |
| `ابكسبوس_بريدج_تاتشيون_تاتشيون_يفينت_بريدج_ديسباتش` | `abxbus.bridge_tachyon.TachyonEventBridge.dispatch` | دالة |
| `ابكسبوس_بريدج_تاتشيون_تاتشيون_يفينت_بريدج_عند` | `abxbus.bridge_tachyon.TachyonEventBridge.on` | دالة |
| `ابكسبوس_بريدج_تاتشيون_تاتشيون_يفينت_بريدج_يميت` | `abxbus.bridge_tachyon.TachyonEventBridge.emit` | دالة |
| `ابكسبوس_بريدج_جسونل_JSONL_يفينت_بريدج` | `abxbus.bridge_jsonl.JSONLEventBridge` | دالة |
| `ابكسبوس_بريدج_جسونل_JSONL_يفينت_بريدج_أغلق` | `abxbus.bridge_jsonl.JSONLEventBridge.close` | دالة |
| `ابكسبوس_بريدج_جسونل_JSONL_يفينت_بريدج_بدء` | `abxbus.bridge_jsonl.JSONLEventBridge.start` | دالة |
| `ابكسبوس_بريدج_جسونل_JSONL_يفينت_بريدج_ديسباتش` | `abxbus.bridge_jsonl.JSONLEventBridge.dispatch` | دالة |
| `ابكسبوس_بريدج_جسونل_JSONL_يفينت_بريدج_عند` | `abxbus.bridge_jsonl.JSONLEventBridge.on` | دالة |
| `ابكسبوس_بريدج_جسونل_JSONL_يفينت_بريدج_يميت` | `abxbus.bridge_jsonl.JSONLEventBridge.emit` | دالة |
| `ابكسبوس_بريدج_ريديس_ريديس_يفينت_بريدج` | `abxbus.bridge_redis.RedisEventBridge` | دالة |
| `ابكسبوس_بريدج_ريديس_ريديس_يفينت_بريدج_أغلق` | `abxbus.bridge_redis.RedisEventBridge.close` | دالة |
| `ابكسبوس_بريدج_ريديس_ريديس_يفينت_بريدج_بدء` | `abxbus.bridge_redis.RedisEventBridge.start` | دالة |
| `ابكسبوس_بريدج_ريديس_ريديس_يفينت_بريدج_ديسباتش` | `abxbus.bridge_redis.RedisEventBridge.dispatch` | دالة |
| `ابكسبوس_بريدج_ريديس_ريديس_يفينت_بريدج_عند` | `abxbus.bridge_redis.RedisEventBridge.on` | دالة |
| `ابكسبوس_بريدج_ريديس_ريديس_يفينت_بريدج_يميت` | `abxbus.bridge_redis.RedisEventBridge.emit` | دالة |
| `ابكسبوس_بريدج_سقليت_SQ_ليت_يفينت_بريدج` | `abxbus.bridge_sqlite.SQLiteEventBridge` | دالة |
| `ابكسبوس_بريدج_سقليت_SQ_ليت_يفينت_بريدج_أغلق` | `abxbus.bridge_sqlite.SQLiteEventBridge.close` | دالة |
| `ابكسبوس_بريدج_سقليت_SQ_ليت_يفينت_بريدج_بدء` | `abxbus.bridge_sqlite.SQLiteEventBridge.start` | دالة |
| `ابكسبوس_بريدج_سقليت_SQ_ليت_يفينت_بريدج_ديسباتش` | `abxbus.bridge_sqlite.SQLiteEventBridge.dispatch` | دالة |
| `ابكسبوس_بريدج_سقليت_SQ_ليت_يفينت_بريدج_عند` | `abxbus.bridge_sqlite.SQLiteEventBridge.on` | دالة |
| `ابكسبوس_بريدج_سقليت_SQ_ليت_يفينت_بريدج_يميت` | `abxbus.bridge_sqlite.SQLiteEventBridge.emit` | دالة |
| `ابكسبوس_بريدج_ناتس_NATS_يفينت_بريدج` | `abxbus.bridge_nats.NATSEventBridge` | دالة |
| `ابكسبوس_بريدج_ناتس_NATS_يفينت_بريدج_أغلق` | `abxbus.bridge_nats.NATSEventBridge.close` | دالة |
| `ابكسبوس_بريدج_ناتس_NATS_يفينت_بريدج_بدء` | `abxbus.bridge_nats.NATSEventBridge.start` | دالة |
| `ابكسبوس_بريدج_ناتس_NATS_يفينت_بريدج_ديسباتش` | `abxbus.bridge_nats.NATSEventBridge.dispatch` | دالة |
| `ابكسبوس_بريدج_ناتس_NATS_يفينت_بريدج_عند` | `abxbus.bridge_nats.NATSEventBridge.on` | دالة |
| `ابكسبوس_بريدج_ناتس_NATS_يفينت_بريدج_يميت` | `abxbus.bridge_nats.NATSEventBridge.emit` | دالة |
| `ابكسبوس_بريدجيس_HTTP_يفينت_بريدج` | `abxbus.bridges.HTTPEventBridge` | دالة |
| `ابكسبوس_بريدجيس_سوكيت_يفينت_بريدج` | `abxbus.bridges.SocketEventBridge` | دالة |
| `ابكسبوس_بريدجيس_يفينت_بريدج` | `abxbus.bridges.EventBridge` | دالة |
| `ابكسبوس_بريدجيس_يفينت_بريدج_أغلق` | `abxbus.bridges.EventBridge.close` | دالة |
| `ابكسبوس_بريدجيس_يفينت_بريدج_بدء` | `abxbus.bridges.EventBridge.start` | دالة |
| `ابكسبوس_بريدجيس_يفينت_بريدج_ديسباتش` | `abxbus.bridges.EventBridge.dispatch` | دالة |
| `ابكسبوس_بريدجيس_يفينت_بريدج_عند` | `abxbus.bridges.EventBridge.on` | دالة |
| `ابكسبوس_بريدجيس_يفينت_بريدج_يميت` | `abxbus.bridges.EventBridge.emit` | دالة |
| `ابكسبوس_تسجيل_سجل_مهلة_تري` | `abxbus.logging.log_timeout_tree` | دالة |
| `ابكسبوس_تسجيل_سجل_يفينت_تري` | `abxbus.logging.log_event_tree` | دالة |
| `ابكسبوس_تسجيل_سجل_يفينت_نتيجة_تري` | `abxbus.logging.log_event_result_tree` | دالة |
| `ابكسبوس_تسجيل_سجل_يفينتبوس_تري` | `abxbus.logging.log_eventbus_tree` | دالة |
| `ابكسبوس_تسجيل_فورمات_تيميستامب` | `abxbus.logging.format_timestamp` | دالة |
| `ابكسبوس_تسجيل_فورمات_نتيجة_قيمة` | `abxbus.logging.format_result_value` | دالة |
| `ابكسبوس_جسونستشيما_بيدانتيك_موديل_إلى_جسون_ستشيما` | `abxbus.jsonschema.pydantic_model_to_json_schema` | دالة |
| `ابكسبوس_جسونستشيما_بيدانتيك_موديل_فروم_جسون_ستشيما` | `abxbus.jsonschema.pydantic_model_from_json_schema` | دالة |
| `ابكسبوس_جسونستشيما_جلب_فيلد_بارامس_فروم_فيلد_ستشيما` | `abxbus.jsonschema.get_field_params_from_field_schema` | دالة |
| `ابكسبوس_جسونستشيما_فاليدات_جسون_ستشيما_قيمة` | `abxbus.jsonschema.validate_json_schema_value` | دالة |
| `ابكسبوس_جسونستشيما_فاليدات_نتيجة_اجينست_نوع` | `abxbus.jsonschema.validate_result_against_type` | دالة |
| `ابكسبوس_جسونستشيما_نتيجة_نوع_يدينتيفير_فروم_ستشيما` | `abxbus.jsonschema.result_type_identifier_from_schema` | دالة |
| `ابكسبوس_جسونستشيما_نورماليز_جسون_ستشيما` | `abxbus.jsonschema.normalize_json_schema` | دالة |
| `ابكسبوس_جسونستشيما_نورماليز_نتيجة_قاموس` | `abxbus.jsonschema.normalize_result_dict` | دالة |
| `ابكسبوس_قفل_ماناجير_رينترانت_قفل` | `abxbus.lock_manager.ReentrantLock` | دالة |
| `ابكسبوس_قفل_ماناجير_رينترانت_قفل_ريسيت_كونتيكست_مارك` | `abxbus.lock_manager.ReentrantLock.reset_context_mark` | دالة |
| `ابكسبوس_قفل_ماناجير_رينترانت_قفل_لوكيد` | `abxbus.lock_manager.ReentrantLock.locked` | دالة |
| `ابكسبوس_قفل_ماناجير_رينترانت_قفل_مارك_هيلد_ين_كورينت_كونتيكست` | `abxbus.lock_manager.ReentrantLock.mark_held_in_current_context` | دالة |
| `ابكسبوس_قفل_ماناجير_قفل_ماناجير` | `abxbus.lock_manager.LockManager` | دالة |
| `ابكسبوس_قفل_ماناجير_قفل_ماناجير_بروتوكول` | `abxbus.lock_manager.LockManagerProtocol` | دالة |
| `ابكسبوس_قفل_ماناجير_قفل_ماناجير_بروتوكول_جلب_قفل_فور_يفينت` | `abxbus.lock_manager.LockManagerProtocol.get_lock_for_event` | دالة |
| `ابكسبوس_قفل_ماناجير_قفل_ماناجير_بروتوكول_جلب_قفل_فور_يفينت_هاندلير` | `abxbus.lock_manager.LockManagerProtocol.get_lock_for_event_handler` | دالة |
| `ابكسبوس_قفل_ماناجير_قفل_ماناجير_جلب_قفل_فور_يفينت` | `abxbus.lock_manager.LockManager.get_lock_for_event` | دالة |
| `ابكسبوس_قفل_ماناجير_قفل_ماناجير_جلب_قفل_فور_يفينت_هاندلير` | `abxbus.lock_manager.LockManager.get_lock_for_event_handler` | دالة |
| `ابكسبوس_ميدليواريس_SQ_ليت_هيستوري_ميرور_ميدليوار` | `abxbus.middlewares.SQLiteHistoryMirrorMiddleware` | دالة |
| `ابكسبوس_ميدليواريس_SQ_ليت_هيستوري_ميرور_ميدليوار_أغلق` | `abxbus.middlewares.SQLiteHistoryMirrorMiddleware.close` | دالة |
| `ابكسبوس_ميدليواريس_SQ_ليت_هيستوري_ميرور_ميدليوار_عند_يفينت_تشانج` | `abxbus.middlewares.SQLiteHistoryMirrorMiddleware.on_event_change` | دالة |
| `ابكسبوس_ميدليواريس_SQ_ليت_هيستوري_ميرور_ميدليوار_عند_يفينت_نتيجة_تشانج` | `abxbus.middlewares.SQLiteHistoryMirrorMiddleware.on_event_result_change` | دالة |
| `ابكسبوس_ميدليواريس_WAL_يفينت_بوس_ميدليوار` | `abxbus.middlewares.WALEventBusMiddleware` | دالة |
| `ابكسبوس_ميدليواريس_WAL_يفينت_بوس_ميدليوار_عند_يفينت_تشانج` | `abxbus.middlewares.WALEventBusMiddleware.on_event_change` | دالة |
| `ابكسبوس_ميدليواريس_اوتو_خطأ_يفينت` | `abxbus.middlewares.AutoErrorEvent` | دالة |
| `ابكسبوس_ميدليواريس_اوتو_خطأ_يفينت_موديل_بوست_ينيت` | `abxbus.middlewares.AutoErrorEvent.model_post_init` | دالة |
| `ابكسبوس_ميدليواريس_اوتو_خطأ_يفينت_ميدليوار` | `abxbus.middlewares.AutoErrorEventMiddleware` | دالة |
| `ابكسبوس_ميدليواريس_اوتو_خطأ_يفينت_ميدليوار_عند_يفينت_نتيجة_تشانج` | `abxbus.middlewares.AutoErrorEventMiddleware.on_event_result_change` | دالة |
| `ابكسبوس_ميدليواريس_اوتو_ريتورن_يفينت` | `abxbus.middlewares.AutoReturnEvent` | دالة |
| `ابكسبوس_ميدليواريس_اوتو_ريتورن_يفينت_موديل_بوست_ينيت` | `abxbus.middlewares.AutoReturnEvent.model_post_init` | دالة |
| `ابكسبوس_ميدليواريس_اوتو_ريتورن_يفينت_ميدليوار` | `abxbus.middlewares.AutoReturnEventMiddleware` | دالة |
| `ابكسبوس_ميدليواريس_اوتو_ريتورن_يفينت_ميدليوار_عند_يفينت_نتيجة_تشانج` | `abxbus.middlewares.AutoReturnEventMiddleware.on_event_result_change` | دالة |
| `ابكسبوس_ميدليواريس_اوتو_هاندلير_تشانج_يفينت_ميدليوار` | `abxbus.middlewares.AutoHandlerChangeEventMiddleware` | دالة |
| `ابكسبوس_ميدليواريس_اوتو_هاندلير_تشانج_يفينت_ميدليوار_عند_بوس_هاندليرس_تشانج` | `abxbus.middlewares.AutoHandlerChangeEventMiddleware.on_bus_handlers_change` | دالة |
| `ابكسبوس_ميدليواريس_بوس_هاندلير_ريجيستيريد_يفينت` | `abxbus.middlewares.BusHandlerRegisteredEvent` | دالة |
| `ابكسبوس_ميدليواريس_بوس_هاندلير_ريجيستيريد_يفينت_موديل_بوست_ينيت` | `abxbus.middlewares.BusHandlerRegisteredEvent.model_post_init` | دالة |
| `ابكسبوس_ميدليواريس_بوس_هاندلير_ونريجيستيريد_يفينت` | `abxbus.middlewares.BusHandlerUnregisteredEvent` | دالة |
| `ابكسبوس_ميدليواريس_بوس_هاندلير_ونريجيستيريد_يفينت_موديل_بوست_ينيت` | `abxbus.middlewares.BusHandlerUnregisteredEvent.model_post_init` | دالة |
| `ابكسبوس_ميدليواريس_لوجير_يفينت_بوس_ميدليوار` | `abxbus.middlewares.LoggerEventBusMiddleware` | دالة |
| `ابكسبوس_ميدليواريس_لوجير_يفينت_بوس_ميدليوار_عند_يفينت_تشانج` | `abxbus.middlewares.LoggerEventBusMiddleware.on_event_change` | دالة |
| `ابكسبوس_ميدليواريس_وتيل_تراسينج_ميدليوار` | `abxbus.middlewares.OtelTracingMiddleware` | دالة |
| `ابكسبوس_ميدليواريس_وتيل_تراسينج_ميدليوار_عند_يفينت_تشانج` | `abxbus.middlewares.OtelTracingMiddleware.on_event_change` | دالة |
| `ابكسبوس_ميدليواريس_وتيل_تراسينج_ميدليوار_عند_يفينت_نتيجة_تشانج` | `abxbus.middlewares.OtelTracingMiddleware.on_event_result_change` | دالة |
| `ابكسبوس_ميدليواريس_يفينت_بوس_ميدليوار` | `abxbus.middlewares.EventBusMiddleware` | دالة |
| `ابكسبوس_ميدليواريس_يفينت_بوس_ميدليوار_عند_بوس_هاندليرس_تشانج` | `abxbus.middlewares.EventBusMiddleware.on_bus_handlers_change` | دالة |
| `ابكسبوس_ميدليواريس_يفينت_بوس_ميدليوار_عند_يفينت_تشانج` | `abxbus.middlewares.EventBusMiddleware.on_event_change` | دالة |
| `ابكسبوس_ميدليواريس_يفينت_بوس_ميدليوار_عند_يفينت_نتيجة_تشانج` | `abxbus.middlewares.EventBusMiddleware.on_event_result_change` | دالة |
| `ابكسبوس_هيلبيرس_سجل_فيلتيريد_تراسيباك` | `abxbus.helpers.log_filtered_traceback` | دالة |
| `ابكسبوس_هيلبيرس_شغّل_ويث_مهلة` | `abxbus.helpers.run_with_timeout` | دالة |
| `ابكسبوس_هيلبيرس_كانسيل_اند_اويت` | `abxbus.helpers.cancel_and_await` | دالة |
| `ابكسبوس_هيلبيرس_كلين_شوتدون_كويوي` | `abxbus.helpers.CleanShutdownQueue` | دالة |
| `ابكسبوس_هيلبيرس_كلين_شوتدون_كويوي_احذف_عنصر` | `abxbus.helpers.CleanShutdownQueue.remove_item` | دالة |
| `ابكسبوس_هيلبيرس_كلين_شوتدون_كويوي_بوت` | `abxbus.helpers.CleanShutdownQueue.put` | دالة |
| `ابكسبوس_هيلبيرس_كلين_شوتدون_كويوي_بوت_نويت` | `abxbus.helpers.CleanShutdownQueue.put_nowait` | دالة |
| `ابكسبوس_هيلبيرس_كلين_شوتدون_كويوي_تكرار_عناصر` | `abxbus.helpers.CleanShutdownQueue.iter_items` | دالة |
| `ابكسبوس_هيلبيرس_كلين_شوتدون_كويوي_جلب` | `abxbus.helpers.CleanShutdownQueue.get` | دالة |
| `ابكسبوس_هيلبيرس_كلين_شوتدون_كويوي_جلب_نويت` | `abxbus.helpers.CleanShutdownQueue.get_nowait` | دالة |
| `ابكسبوس_هيلبيرس_كلين_شوتدون_كويوي_شوتدون` | `abxbus.helpers.CleanShutdownQueue.shutdown` | دالة |
| `ابكسبوس_هيلبيرس_كويوي_شوت_دون` | `abxbus.helpers.QueueShutDown` | دالة |
| `ابكسبوس_هيلبيرس_مونوتونيك_تاريخ_ووقت` | `abxbus.helpers.monotonic_datetime` | دالة |
| `ابكسبوس_هيلبيرس_وقت_يكسيكوتيون` | `abxbus.helpers.time_execution` | دالة |
| `ابكسبوس_هيلبيرس_يكستراكت_باسيموديل_جينيريك_ارج` | `abxbus.helpers.extract_basemodel_generic_arg` | دالة |
| `ابكسبوس_يفينت_بوس_جلب_كورينت_هاندلير_يد` | `abxbus.event_bus.get_current_handler_id` | دالة |
| `ابكسبوس_يفينت_بوس_جلب_كورينت_يفينت` | `abxbus.event_bus.get_current_event` | دالة |
| `ابكسبوس_يفينت_بوس_جلب_كورينت_يفينتبوس` | `abxbus.event_bus.get_current_eventbus` | دالة |
| `ابكسبوس_يفينت_بوس_جلوبال_يفينت_بوس_ريجيستري` | `abxbus.event_bus.GlobalEventBusRegistry` | دالة |
| `ابكسبوس_يفينت_بوس_جلوبال_يفينت_بوس_ريجيستري_أضف` | `abxbus.event_bus.GlobalEventBusRegistry.add` | دالة |
| `ابكسبوس_يفينت_بوس_جلوبال_يفينت_بوس_ريجيستري_تجاهل` | `abxbus.event_bus.GlobalEventBusRegistry.discard` | دالة |
| `ابكسبوس_يفينت_بوس_جلوبال_يفينت_بوس_ريجيستري_يملك` | `abxbus.event_bus.GlobalEventBusRegistry.has` | دالة |
| `ابكسبوس_يفينت_بوس_كورينت_هاندلير_كونتيكست_هل_ستال` | `abxbus.event_bus.current_handler_context_is_stale` | دالة |
| `ابكسبوس_يفينت_بوس_يفينت_بوس` | `abxbus.event_bus.EventBus` | دالة |
| `ابكسبوس_يفينت_بوس_يفينت_بوس_احذف_يفينت_فروم_بيندينج_كويوي` | `abxbus.event_bus.EventBus.remove_event_from_pending_queue` | دالة |
| `ابكسبوس_يفينت_بوس_يفينت_بوس_انتظار_ونتيل_يدل` | `abxbus.event_bus.EventBus.wait_until_idle` | دالة |
| `ابكسبوس_يفينت_بوس_يفينت_بوس_تكرار_كل_ينستانسيس` | `abxbus.event_bus.EventBus.iter_all_instances` | دالة |
| `ابكسبوس_يفينت_بوس_يفينت_بوس_جد` | `abxbus.event_bus.EventBus.find` | دالة |
| `ابكسبوس_يفينت_بوس_يفينت_بوس_ديسباتش` | `abxbus.event_bus.EventBus.dispatch` | دالة |
| `ابكسبوس_يفينت_بوس_يفينت_بوس_ديستروي` | `abxbus.event_bus.EventBus.destroy` | دالة |
| `ابكسبوس_يفينت_بوس_يفينت_بوس_ستيب` | `abxbus.event_bus.EventBus.step` | دالة |
| `ابكسبوس_يفينت_بوس_يفينت_بوس_سجل_تري` | `abxbus.event_bus.EventBus.log_tree` | دالة |
| `ابكسبوس_يفينت_بوس_يفينت_بوس_صفّي` | `abxbus.event_bus.EventBus.filter` | دالة |
| `ابكسبوس_يفينت_بوس_يفينت_بوس_عند` | `abxbus.event_bus.EventBus.on` | دالة |
| `ابكسبوس_يفينت_بوس_يفينت_بوس_عند_بوس_هاندليرس_تشانج` | `abxbus.event_bus.EventBus.on_bus_handlers_change` | دالة |
| `ابكسبوس_يفينت_بوس_يفينت_بوس_عند_يفينت_تشانج` | `abxbus.event_bus.EventBus.on_event_change` | دالة |
| `ابكسبوس_يفينت_بوس_يفينت_بوس_عند_يفينت_نتيجة_تشانج` | `abxbus.event_bus.EventBus.on_event_result_change` | دالة |
| `ابكسبوس_يفينت_بوس_يفينت_بوس_فاليدات` | `abxbus.event_bus.EventBus.validate` | دالة |
| `ابكسبوس_يفينت_بوس_يفينت_بوس_كويوي_يحتوي_يفينت_يد` | `abxbus.event_bus.EventBus.queue_contains_event_id` | دالة |
| `ابكسبوس_يفينت_بوس_يفينت_بوس_مارك_بيندينج_كويوي_تاسك_دون` | `abxbus.event_bus.EventBus.mark_pending_queue_task_done` | دالة |
| `ابكسبوس_يفينت_بوس_يفينت_بوس_موديل_فرّغ` | `abxbus.event_bus.EventBus.model_dump` | دالة |
| `ابكسبوس_يفينت_بوس_يفينت_بوس_موديل_فرّغ_جسون` | `abxbus.event_bus.EventBus.model_dump_json` | دالة |
| `ابكسبوس_يفينت_بوس_يفينت_بوس_هل_يفينت_بروسيسينج` | `abxbus.event_bus.EventBus.is_event_processing` | دالة |
| `ابكسبوس_يفينت_بوس_يفينت_بوس_هل_يفينت_ينفليغت_ور_كويويد` | `abxbus.event_bus.EventBus.is_event_inflight_or_queued` | دالة |
| `ابكسبوس_يفينت_بوس_يفينت_بوس_وف` | `abxbus.event_bus.EventBus.off` | دالة |
| `ابكسبوس_يفينت_بوس_يفينت_بوس_يفينت_هل_بارينت_من` | `abxbus.event_bus.EventBus.event_is_parent_of` | دالة |
| `ابكسبوس_يفينت_بوس_يفينت_بوس_يفينت_هل_تشيلد_من` | `abxbus.event_bus.EventBus.event_is_child_of` | دالة |
| `ابكسبوس_يفينت_بوس_يفينت_بوس_يميت` | `abxbus.event_bus.EventBus.emit` | دالة |
| `ابكسبوس_يفينت_بوس_ين_هاندلير_كونتيكست` | `abxbus.event_bus.in_handler_context` | دالة |
| `ابكسبوس_يفينت_هاندلير_اسينك_يفينت_هاندلير_فونك` | `abxbus.event_handler.AsyncEventHandlerFunc` | دالة |
| `ابكسبوس_يفينت_هاندلير_اسينك_يفينت_هاندلير_كلاس_ميثود` | `abxbus.event_handler.AsyncEventHandlerClassMethod` | دالة |
| `ابكسبوس_يفينت_هاندلير_اسينك_يفينت_هاندلير_ميثود` | `abxbus.event_handler.AsyncEventHandlerMethod` | دالة |
| `ابكسبوس_يفينت_هاندلير_يفينت_هاندلير` | `abxbus.event_handler.EventHandler` | دالة |
| `ابكسبوس_يفينت_هاندلير_يفينت_هاندلير_ابورتيد_خطأ` | `abxbus.event_handler.EventHandlerAbortedError` | دالة |
| `ابكسبوس_يفينت_هاندلير_يفينت_هاندلير_جلب_كالابل_هاندلير_اسم` | `abxbus.event_handler.EventHandler.get_callable_handler_name` | دالة |
| `ابكسبوس_يفينت_هاندلير_يفينت_هاندلير_فروم_كالابل` | `abxbus.event_handler.EventHandler.from_callable` | دالة |
| `ابكسبوس_يفينت_هاندلير_يفينت_هاندلير_فونك` | `abxbus.event_handler.EventHandlerFunc` | دالة |
| `ابكسبوس_يفينت_هاندلير_يفينت_هاندلير_كانسيليد_خطأ` | `abxbus.event_handler.EventHandlerCancelledError` | دالة |
| `ابكسبوس_يفينت_هاندلير_يفينت_هاندلير_كلاس_ميثود` | `abxbus.event_handler.EventHandlerClassMethod` | دالة |
| `ابكسبوس_يفينت_هاندلير_يفينت_هاندلير_كومبوت_هاندلير_يد` | `abxbus.event_handler.EventHandler.compute_handler_id` | دالة |
| `ابكسبوس_يفينت_هاندلير_يفينت_هاندلير_مهلة_خطأ` | `abxbus.event_handler.EventHandlerTimeoutError` | دالة |
| `ابكسبوس_يفينت_هاندلير_يفينت_هاندلير_موديل_بوست_ينيت` | `abxbus.event_handler.EventHandler.model_post_init` | دالة |
| `ابكسبوس_يفينت_هاندلير_يفينت_هاندلير_ميثود` | `abxbus.event_handler.EventHandlerMethod` | دالة |
| `ابكسبوس_يفينت_هاندلير_يفينت_هاندلير_نتيجة_ستشيما_خطأ` | `abxbus.event_handler.EventHandlerResultSchemaError` | دالة |
| `ابكسبوس_يفينت_هيستوري_يفينت_هيستوري` | `abxbus.event_history.EventHistory` | دالة |
| `ابكسبوس_يفينت_هيستوري_يفينت_هيستوري_أضف_يفينت` | `abxbus.event_history.EventHistory.add_event` | دالة |
| `ابكسبوس_يفينت_هيستوري_يفينت_هيستوري_احذف_يفينت` | `abxbus.event_history.EventHistory.remove_event` | دالة |
| `ابكسبوس_يفينت_هيستوري_يفينت_هيستوري_تريم_يفينت_هيستوري` | `abxbus.event_history.EventHistory.trim_event_history` | دالة |
| `ابكسبوس_يفينت_هيستوري_يفينت_هيستوري_جد` | `abxbus.event_history.EventHistory.find` | دالة |
| `ابكسبوس_يفينت_هيستوري_يفينت_هيستوري_جلب_يفينت` | `abxbus.event_history.EventHistory.get_event` | دالة |
| `ابكسبوس_يفينت_هيستوري_يفينت_هيستوري_ريتين` | `abxbus.event_history.EventHistory.retain` | دالة |
| `ابكسبوس_يفينت_هيستوري_يفينت_هيستوري_صفّي` | `abxbus.event_history.EventHistory.filter` | دالة |
| `ابكسبوس_يفينت_هيستوري_يفينت_هيستوري_نورماليز_يفينت_باتيرن` | `abxbus.event_history.EventHistory.normalize_event_pattern` | دالة |
| `ابكسبوس_يفينت_هيستوري_يفينت_هيستوري_يفينت_هل_تشيلد_من` | `abxbus.event_history.EventHistory.event_is_child_of` | دالة |
| `ابكسبوس_يفينت_هيستوري_يفينت_هيستوري_يملك_يفينت` | `abxbus.event_history.EventHistory.has_event` | دالة |
| `ابكسبوس_يفينتس_سوك_جينيراتيد_يفينتس` | `abxbus.events_suck.GeneratedEvents` | دالة |
| `ابكسبوس_يفينتس_سوك_ماك_هاندلير` | `abxbus.events_suck.make_handler` | دالة |
| `ابكسبوس_يفينتس_سوك_ماك_يفينتس` | `abxbus.events_suck.make_events` | دالة |
| `ابكسبوس_يفينتس_سوك_وراب` | `abxbus.events_suck.wrap` | دالة |
| `ابكسبوس_أساس_يفينت_TYPE_تشيكينج` | `abxbus.base_event.TYPE_CHECKING` | ثابت |
| `ابكسبوس_أساس_يفينت_ابكسبوس_تسجيل_LEVEL` | `abxbus.base_event.ABXBUS_LOGGING_LEVEL` | ثابت |
| `ابكسبوس_أساس_يفينت_ليبراري_فيرسيون` | `abxbus.base_event.LIBRARY_VERSION` | ثابت |
| `ابكسبوس_أساس_يفينت_يفينت_ستاتوس_بيندينج` | `abxbus.base_event.EventStatus.PENDING` | ثابت |
| `ابكسبوس_أساس_يفينت_يفينت_ستاتوس_ستارتيد` | `abxbus.base_event.EventStatus.STARTED` | ثابت |
| `ابكسبوس_أساس_يفينت_يفينت_ستاتوس_كومبليتيد` | `abxbus.base_event.EventStatus.COMPLETED` | ثابت |
| `ابكسبوس_أساس_يفينت_يفينت_كونكورينسي_نمط_BUS_سيريال` | `abxbus.base_event.EventConcurrencyMode.BUS_SERIAL` | ثابت |
| `ابكسبوس_أساس_يفينت_يفينت_كونكورينسي_نمط_باراليل` | `abxbus.base_event.EventConcurrencyMode.PARALLEL` | ثابت |
| `ابكسبوس_أساس_يفينت_يفينت_كونكورينسي_نمط_جلوبال_سيريال` | `abxbus.base_event.EventConcurrencyMode.GLOBAL_SERIAL` | ثابت |
| `ابكسبوس_أساس_يفينت_يفينت_هاندلير_كومبليتيون_نمط_ALL` | `abxbus.base_event.EventHandlerCompletionMode.ALL` | ثابت |
| `ابكسبوس_أساس_يفينت_يفينت_هاندلير_كومبليتيون_نمط_FIRST` | `abxbus.base_event.EventHandlerCompletionMode.FIRST` | ثابت |
| `ابكسبوس_أساس_يفينت_يفينت_هاندلير_كونكورينسي_نمط_باراليل` | `abxbus.base_event.EventHandlerConcurrencyMode.PARALLEL` | ثابت |
| `ابكسبوس_أساس_يفينت_يفينت_هاندلير_كونكورينسي_نمط_سيريال` | `abxbus.base_event.EventHandlerConcurrencyMode.SERIAL` | ثابت |
| `ابكسبوس_إعادة_محاولة_RETRY_SLOW_وارنينج_ARGS_MAX_طول` | `abxbus.retry.RETRY_SLOW_WARNING_ARGS_MAX_LENGTH` | ثابت |
| `ابكسبوس_إعادة_محاولة_RETRY_SLOW_وارنينج_ثروتل_ثوانٍ` | `abxbus.retry.RETRY_SLOW_WARNING_THROTTLE_SECONDS` | ثابت |
| `ابكسبوس_إعادة_محاولة_بسوتيل_افيلابل` | `abxbus.retry.PSUTIL_AVAILABLE` | ثابت |
| `ابكسبوس_إعادة_محاولة_مولتيبروسيس_STALE_LOCK_ثوانٍ` | `abxbus.retry.MULTIPROCESS_STALE_LOCK_SECONDS` | ثابت |
| `ابكسبوس_بريدجيس_TYPE_تشيكينج` | `abxbus.bridges.TYPE_CHECKING` | ثابت |
| `ابكسبوس_بريدجيس_UNIX_سوكيت_MAX_PATH_CHARS` | `abxbus.bridges.UNIX_SOCKET_MAX_PATH_CHARS` | ثابت |
| `ابكسبوس_تسجيل_TYPE_تشيكينج` | `abxbus.logging.TYPE_CHECKING` | ثابت |
| `ابكسبوس_جسونستشيما_JSON_ستشيما_DRAFT` | `abxbus.jsonschema.JSON_SCHEMA_DRAFT` | ثابت |
| `ابكسبوس_قفل_ماناجير_TYPE_تشيكينج` | `abxbus.lock_manager.TYPE_CHECKING` | ثابت |
| `ابكسبوس_ميدليواريس_TYPE_تشيكينج` | `abxbus.middlewares.TYPE_CHECKING` | ثابت |
| `ابكسبوس_يفينت_بوس_ابكسبوس_تسجيل_LEVEL` | `abxbus.event_bus.ABXBUS_LOGGING_LEVEL` | ثابت |
| `ابكسبوس_يفينت_هاندلير_TYPE_تشيكينج` | `abxbus.event_handler.TYPE_CHECKING` | ثابت |

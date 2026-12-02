# مكتبة waitress للغة APL

خادم WSGI خفيف. كلمات عربية للغة APL تلف حزمة Python الحقيقية `waitress`.

## التثبيت

```
عمار مكتبة تحميل waitress
```

أو من داخل مشروعك:

```apl
استورد waitress
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `waitress`، فلازم تكون متسطبة:

```
pip install waitress
```

## الكلمات اللي بتضيفها

**237 عنصراً عربياً** (الدوال: 197، الثوابت: 40).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `ويتريس_ادجوستمينتس_ادجوستمينتس` | `waitress.adjustments.Adjustments` | دالة |
| `ويتريس_ادجوستمينتس_ادجوستمينتس_بارس_ارجس` | `waitress.adjustments.Adjustments.parse_args` | دالة |
| `ويتريس_ادجوستمينتس_ادجوستمينتس_تشيك_سوكيتس` | `waitress.adjustments.Adjustments.check_sockets` | دالة |
| `ويتريس_ادجوستمينتس_اس_سوكيت_قائمة` | `waitress.adjustments.as_socket_list` | دالة |
| `ويتريس_ادجوستمينتس_اسبول` | `waitress.adjustments.asbool` | دالة |
| `ويتريس_ادجوستمينتس_اسليست` | `waitress.adjustments.aslist` | دالة |
| `ويتريس_ادجوستمينتس_اسليست_كرونلي` | `waitress.adjustments.aslist_cronly` | دالة |
| `ويتريس_ادجوستمينتس_اسوكتال` | `waitress.adjustments.asoctal` | دالة |
| `ويتريس_ادجوستمينتس_اسيت` | `waitress.adjustments.asset` | دالة |
| `ويتريس_ادجوستمينتس_سلاش_ثابت_نص` | `waitress.adjustments.slash_fixed_str` | دالة |
| `ويتريس_ادجوستمينتس_نص_يفتروثي` | `waitress.adjustments.str_iftruthy` | دالة |
| `ويتريس_بارسير_HTTP_ريكويست_بارسير` | `waitress.parser.HTTPRequestParser` | دالة |
| `ويتريس_بارسير_HTTP_ريكويست_بارسير_أغلق` | `waitress.parser.HTTPRequestParser.close` | دالة |
| `ويتريس_بارسير_HTTP_ريكويست_بارسير_بارس_هيدير` | `waitress.parser.HTTPRequestParser.parse_header` | دالة |
| `ويتريس_بارسير_HTTP_ريكويست_بارسير_جلب_بودي_تدفق` | `waitress.parser.HTTPRequestParser.get_body_stream` | دالة |
| `ويتريس_بارسير_HTTP_ريكويست_بارسير_ريسيفيد` | `waitress.parser.HTTPRequestParser.received` | دالة |
| `ويتريس_بارسير_بارسينج_خطأ` | `waitress.parser.ParsingError` | دالة |
| `ويتريس_بارسير_ترانسفير_ينكودينج_نوت_يمبليمينتيد` | `waitress.parser.TransferEncodingNotImplemented` | دالة |
| `ويتريس_بارسير_جلب_هيدير_أسطر` | `waitress.parser.get_header_lines` | دالة |
| `ويتريس_بارسير_قسّم_وري` | `waitress.parser.split_uri` | دالة |
| `ويتريس_بارسير_كراك_أول_سطر` | `waitress.parser.crack_first_line` | دالة |
| `ويتريس_بارسير_ونكوت_بايتات_إلى_وسجي` | `waitress.parser.unquote_bytes_to_wsgi` | دالة |
| `ويتريس_بروفيل` | `waitress.profile` | دالة |
| `ويتريس_بروكسي_هيديرس_امسح_ونتروستيد_هيديرس` | `waitress.proxy_headers.clear_untrusted_headers` | دالة |
| `ويتريس_بروكسي_هيديرس_بارس_بروكسي_هيديرس` | `waitress.proxy_headers.parse_proxy_headers` | دالة |
| `ويتريس_بروكسي_هيديرس_بروكسي_هيديرس_ميدليوار` | `waitress.proxy_headers.proxy_headers_middleware` | دالة |
| `ويتريس_بروكسي_هيديرس_ستريب_براكيتس` | `waitress.proxy_headers.strip_brackets` | دالة |
| `ويتريس_بروكسي_هيديرس_فوروارديد` | `waitress.proxy_headers.Forwarded` | دالة |
| `ويتريس_بروكسي_هيديرس_مالفورميد_بروكسي_هيدير` | `waitress.proxy_headers.MalformedProxyHeader` | دالة |
| `ويتريس_بوفيرس_اقرأ_فقط_ملف_باسيد_بوفير` | `waitress.buffers.ReadOnlyFileBasedBuffer` | دالة |
| `ويتريس_بوفيرس_اقرأ_فقط_ملف_باسيد_بوفير_ألحق` | `waitress.buffers.ReadOnlyFileBasedBuffer.append` | دالة |
| `ويتريس_بوفيرس_اقرأ_فقط_ملف_باسيد_بوفير_التالي` | `waitress.buffers.ReadOnlyFileBasedBuffer.next` | دالة |
| `ويتريس_بوفيرس_اقرأ_فقط_ملف_باسيد_بوفير_بريبار` | `waitress.buffers.ReadOnlyFileBasedBuffer.prepare` | دالة |
| `ويتريس_بوفيرس_اقرأ_فقط_ملف_باسيد_بوفير_جلب` | `waitress.buffers.ReadOnlyFileBasedBuffer.get` | دالة |
| `ويتريس_بوفيرس_بايتات_IO_باسيد_بوفير` | `waitress.buffers.BytesIOBasedBuffer` | دالة |
| `ويتريس_بوفيرس_بايتات_IO_باسيد_بوفير_نيوفيل` | `waitress.buffers.BytesIOBasedBuffer.newfile` | دالة |
| `ويتريس_بوفيرس_تيمبفيل_باسيد_بوفير` | `waitress.buffers.TempfileBasedBuffer` | دالة |
| `ويتريس_بوفيرس_تيمبفيل_باسيد_بوفير_نيوفيل` | `waitress.buffers.TempfileBasedBuffer.newfile` | دالة |
| `ويتريس_بوفيرس_ملف_باسيد_بوفير` | `waitress.buffers.FileBasedBuffer` | دالة |
| `ويتريس_بوفيرس_ملف_باسيد_بوفير_أغلق` | `waitress.buffers.FileBasedBuffer.close` | دالة |
| `ويتريس_بوفيرس_ملف_باسيد_بوفير_ألحق` | `waitress.buffers.FileBasedBuffer.append` | دالة |
| `ويتريس_بوفيرس_ملف_باسيد_بوفير_برون` | `waitress.buffers.FileBasedBuffer.prune` | دالة |
| `ويتريس_بوفيرس_ملف_باسيد_بوفير_جلب` | `waitress.buffers.FileBasedBuffer.get` | دالة |
| `ويتريس_بوفيرس_ملف_باسيد_بوفير_جيتفيل` | `waitress.buffers.FileBasedBuffer.getfile` | دالة |
| `ويتريس_بوفيرس_ملف_باسيد_بوفير_سكيب` | `waitress.buffers.FileBasedBuffer.skip` | دالة |
| `ويتريس_بوفيرس_ملف_باسيد_بوفير_نيوفيل` | `waitress.buffers.FileBasedBuffer.newfile` | دالة |
| `ويتريس_بوفيرس_وفيرفلوابل_بوفير` | `waitress.buffers.OverflowableBuffer` | دالة |
| `ويتريس_بوفيرس_وفيرفلوابل_بوفير_أغلق` | `waitress.buffers.OverflowableBuffer.close` | دالة |
| `ويتريس_بوفيرس_وفيرفلوابل_بوفير_ألحق` | `waitress.buffers.OverflowableBuffer.append` | دالة |
| `ويتريس_بوفيرس_وفيرفلوابل_بوفير_برون` | `waitress.buffers.OverflowableBuffer.prune` | دالة |
| `ويتريس_بوفيرس_وفيرفلوابل_بوفير_جلب` | `waitress.buffers.OverflowableBuffer.get` | دالة |
| `ويتريس_بوفيرس_وفيرفلوابل_بوفير_جيتفيل` | `waitress.buffers.OverflowableBuffer.getfile` | دالة |
| `ويتريس_بوفيرس_وفيرفلوابل_بوفير_سكيب` | `waitress.buffers.OverflowableBuffer.skip` | دالة |
| `ويتريس_تاسك_WSGI_تاسك` | `waitress.task.WSGITask` | دالة |
| `ويتريس_تاسك_WSGI_تاسك_جلب_ينفيرونمينت` | `waitress.task.WSGITask.get_environment` | دالة |
| `ويتريس_تاسك_WSGI_تاسك_يكسيكوت` | `waitress.task.WSGITask.execute` | دالة |
| `ويتريس_تاسك_تاسك` | `waitress.task.Task` | دالة |
| `ويتريس_تاسك_تاسك_احذف_كونتينت_طول_هيدير` | `waitress.task.Task.remove_content_length_header` | دالة |
| `ويتريس_تاسك_تاسك_اكتب` | `waitress.task.Task.write` | دالة |
| `ويتريس_تاسك_تاسك_بدء` | `waitress.task.Task.start` | دالة |
| `ويتريس_تاسك_تاسك_بويلد_ريسبونس_هيدير` | `waitress.task.Task.build_response_header` | دالة |
| `ويتريس_تاسك_تاسك_سيرفيك` | `waitress.task.Task.service` | دالة |
| `ويتريس_تاسك_تاسك_ضبط_أغلق_عند_فينيش` | `waitress.task.Task.set_close_on_finish` | دالة |
| `ويتريس_تاسك_تاسك_فينيش` | `waitress.task.Task.finish` | دالة |
| `ويتريس_تاسك_ثريديد_تاسك_ديسباتشير` | `waitress.task.ThreadedTaskDispatcher` | دالة |
| `ويتريس_تاسك_ثريديد_تاسك_ديسباتشير_أضف_تاسك` | `waitress.task.ThreadedTaskDispatcher.add_task` | دالة |
| `ويتريس_تاسك_ثريديد_تاسك_ديسباتشير_بدء_جديد_ثريد` | `waitress.task.ThreadedTaskDispatcher.start_new_thread` | دالة |
| `ويتريس_تاسك_ثريديد_تاسك_ديسباتشير_شوتدون` | `waitress.task.ThreadedTaskDispatcher.shutdown` | دالة |
| `ويتريس_تاسك_ثريديد_تاسك_ديسباتشير_ضبط_ثريد_عدد` | `waitress.task.ThreadedTaskDispatcher.set_thread_count` | دالة |
| `ويتريس_تاسك_ثريديد_تاسك_ديسباتشير_هاندلير_ثريد` | `waitress.task.ThreadedTaskDispatcher.handler_thread` | دالة |
| `ويتريس_تاسك_خطأ_تاسك` | `waitress.task.ErrorTask` | دالة |
| `ويتريس_تاسك_خطأ_تاسك_يكسيكوت` | `waitress.task.ErrorTask.execute` | دالة |
| `ويتريس_تريجير_تريجير` | `waitress.trigger.trigger` | دالة |
| `ويتريس_تشانيل_HTTP_تشانيل` | `waitress.channel.HTTPChannel` | دالة |
| `ويتريس_تشانيل_HTTP_تشانيل_أضف_تشانيل` | `waitress.channel.HTTPChannel.add_channel` | دالة |
| `ويتريس_تشانيل_HTTP_تشانيل_اكتب_سون` | `waitress.channel.HTTPChannel.write_soon` | دالة |
| `ويتريس_تشانيل_HTTP_تشانيل_تشيك_كلينت_ديسكونيكتيد` | `waitress.channel.HTTPChannel.check_client_disconnected` | دالة |
| `ويتريس_تشانيل_HTTP_تشانيل_ديل_تشانيل` | `waitress.channel.HTTPChannel.del_channel` | دالة |
| `ويتريس_تشانيل_HTTP_تشانيل_ريدابل` | `waitress.channel.HTTPChannel.readable` | دالة |
| `ويتريس_تشانيل_HTTP_تشانيل_ريسيفيد` | `waitress.channel.HTTPChannel.received` | دالة |
| `ويتريس_تشانيل_HTTP_تشانيل_سيرفيك` | `waitress.channel.HTTPChannel.service` | دالة |
| `ويتريس_تشانيل_HTTP_تشانيل_سيند_كونتينوي` | `waitress.channel.HTTPChannel.send_continue` | دالة |
| `ويتريس_تشانيل_HTTP_تشانيل_كانسيل` | `waitress.channel.HTTPChannel.cancel` | دالة |
| `ويتريس_تشانيل_HTTP_تشانيل_هاندل_أغلق` | `waitress.channel.HTTPChannel.handle_close` | دالة |
| `ويتريس_تشانيل_HTTP_تشانيل_هاندل_اقرأ` | `waitress.channel.HTTPChannel.handle_read` | دالة |
| `ويتريس_تشانيل_HTTP_تشانيل_هاندل_اكتب` | `waitress.channel.HTTPChannel.handle_write` | دالة |
| `ويتريس_تشانيل_HTTP_تشانيل_وريتابل` | `waitress.channel.HTTPChannel.writable` | دالة |
| `ويتريس_تشانيل_كلينت_ديسكونيكتيد` | `waitress.channel.ClientDisconnected` | دالة |
| `ويتريس_رونير_شغّل` | `waitress.runner.run` | دالة |
| `ويتريس_رونير_شو_استثناء` | `waitress.runner.show_exception` | دالة |
| `ويتريس_رونير_شو_هيلب` | `waitress.runner.show_help` | دالة |
| `ويتريس_ريسيفير_ثابت_تدفق_ريسيفير` | `waitress.receiver.FixedStreamReceiver` | دالة |
| `ويتريس_ريسيفير_ثابت_تدفق_ريسيفير_جيتبوف` | `waitress.receiver.FixedStreamReceiver.getbuf` | دالة |
| `ويتريس_ريسيفير_ثابت_تدفق_ريسيفير_جيتفيل` | `waitress.receiver.FixedStreamReceiver.getfile` | دالة |
| `ويتريس_ريسيفير_ثابت_تدفق_ريسيفير_ريسيفيد` | `waitress.receiver.FixedStreamReceiver.received` | دالة |
| `ويتريس_ريسيفير_مقطّع_ريسيفير` | `waitress.receiver.ChunkedReceiver` | دالة |
| `ويتريس_ريسيفير_مقطّع_ريسيفير_جيتبوف` | `waitress.receiver.ChunkedReceiver.getbuf` | دالة |
| `ويتريس_ريسيفير_مقطّع_ريسيفير_جيتفيل` | `waitress.receiver.ChunkedReceiver.getfile` | دالة |
| `ويتريس_ريسيفير_مقطّع_ريسيفير_ريسيفيد` | `waitress.receiver.ChunkedReceiver.received` | دالة |
| `ويتريس_سيرف` | `waitress.serve` | دالة |
| `ويتريس_سيرف_باست` | `waitress.serve_paste` | دالة |
| `ويتريس_سيرفير_أساس_WSGI_سيرفير` | `waitress.server.BaseWSGIServer` | دالة |
| `ويتريس_سيرفير_أساس_WSGI_سيرفير_أضف_تاسك` | `waitress.server.BaseWSGIServer.add_task` | دالة |
| `ويتريس_سيرفير_أساس_WSGI_سيرفير_أغلق` | `waitress.server.BaseWSGIServer.close` | دالة |
| `ويتريس_سيرفير_أساس_WSGI_سيرفير_اكسيبت_كونيكتيونس` | `waitress.server.BaseWSGIServer.accept_connections` | دالة |
| `ويتريس_سيرفير_أساس_WSGI_سيرفير_برينت_ليستين` | `waitress.server.BaseWSGIServer.print_listen` | دالة |
| `ويتريس_سيرفير_أساس_WSGI_سيرفير_بول_تريجير` | `waitress.server.BaseWSGIServer.pull_trigger` | دالة |
| `ويتريس_سيرفير_أساس_WSGI_سيرفير_بيند_سيرفير_سوكيت` | `waitress.server.BaseWSGIServer.bind_server_socket` | دالة |
| `ويتريس_سيرفير_أساس_WSGI_سيرفير_جيتسوكنام` | `waitress.server.BaseWSGIServer.getsockname` | دالة |
| `ويتريس_سيرفير_أساس_WSGI_سيرفير_ريدابل` | `waitress.server.BaseWSGIServer.readable` | دالة |
| `ويتريس_سيرفير_أساس_WSGI_سيرفير_شغّل` | `waitress.server.BaseWSGIServer.run` | دالة |
| `ويتريس_سيرفير_أساس_WSGI_سيرفير_ضبط_سوكيت_خيارات` | `waitress.server.BaseWSGIServer.set_socket_options` | دالة |
| `ويتريس_سيرفير_أساس_WSGI_سيرفير_فيكس_ادر` | `waitress.server.BaseWSGIServer.fix_addr` | دالة |
| `ويتريس_سيرفير_أساس_WSGI_سيرفير_مينتينانك` | `waitress.server.BaseWSGIServer.maintenance` | دالة |
| `ويتريس_سيرفير_أساس_WSGI_سيرفير_هاندل_اقرأ` | `waitress.server.BaseWSGIServer.handle_read` | دالة |
| `ويتريس_سيرفير_أساس_WSGI_سيرفير_هاندل_اكسيبت` | `waitress.server.BaseWSGIServer.handle_accept` | دالة |
| `ويتريس_سيرفير_أساس_WSGI_سيرفير_هاندل_كونيكت` | `waitress.server.BaseWSGIServer.handle_connect` | دالة |
| `ويتريس_سيرفير_أساس_WSGI_سيرفير_وريتابل` | `waitress.server.BaseWSGIServer.writable` | دالة |
| `ويتريس_سيرفير_إنشاء_سيرفير` | `waitress.server.create_server` | دالة |
| `ويتريس_سيرفير_تكب_WSGI_سيرفير` | `waitress.server.TcpWSGIServer` | دالة |
| `ويتريس_سيرفير_تكب_WSGI_سيرفير_بيند_سيرفير_سوكيت` | `waitress.server.TcpWSGIServer.bind_server_socket` | دالة |
| `ويتريس_سيرفير_تكب_WSGI_سيرفير_جيتسوكنام` | `waitress.server.TcpWSGIServer.getsockname` | دالة |
| `ويتريس_سيرفير_تكب_WSGI_سيرفير_ضبط_سوكيت_خيارات` | `waitress.server.TcpWSGIServer.set_socket_options` | دالة |
| `ويتريس_سيرفير_مولتي_سوكيت_سيرفير` | `waitress.server.MultiSocketServer` | دالة |
| `ويتريس_سيرفير_مولتي_سوكيت_سيرفير_أغلق` | `waitress.server.MultiSocketServer.close` | دالة |
| `ويتريس_سيرفير_مولتي_سوكيت_سيرفير_برينت_ليستين` | `waitress.server.MultiSocketServer.print_listen` | دالة |
| `ويتريس_سيرفير_مولتي_سوكيت_سيرفير_شغّل` | `waitress.server.MultiSocketServer.run` | دالة |
| `ويتريس_سيرفير_ونيكس_WSGI_سيرفير` | `waitress.server.UnixWSGIServer` | دالة |
| `ويتريس_سيرفير_ونيكس_WSGI_سيرفير_بيند_سيرفير_سوكيت` | `waitress.server.UnixWSGIServer.bind_server_socket` | دالة |
| `ويتريس_سيرفير_ونيكس_WSGI_سيرفير_جيتسوكنام` | `waitress.server.UnixWSGIServer.getsockname` | دالة |
| `ويتريس_سيرفير_ونيكس_WSGI_سيرفير_فيكس_ادر` | `waitress.server.UnixWSGIServer.fix_addr` | دالة |
| `ويتريس_واسينكور_أغلق_كل` | `waitress.wasyncore.close_all` | دالة |
| `ويتريس_واسينكور_اقرأ` | `waitress.wasyncore.read` | دالة |
| `ويتريس_واسينكور_اكتب` | `waitress.wasyncore.write` | دالة |
| `ويتريس_واسينكور_بول` | `waitress.wasyncore.poll` | دالة |
| `ويتريس_واسينكور_بول_2` | `waitress.wasyncore.poll2` | دالة |
| `ويتريس_واسينكور_ديسباتشير` | `waitress.wasyncore.dispatcher` | دالة |
| `ويتريس_واسينكور_ديسباتشير_أضف_تشانيل` | `waitress.wasyncore.dispatcher.add_channel` | دالة |
| `ويتريس_واسينكور_ديسباتشير_أغلق` | `waitress.wasyncore.dispatcher.close` | دالة |
| `ويتريس_واسينكور_ديسباتشير_إنشاء_سوكيت` | `waitress.wasyncore.dispatcher.create_socket` | دالة |
| `ويتريس_واسينكور_ديسباتشير_اكسيبت` | `waitress.wasyncore.dispatcher.accept` | دالة |
| `ويتريس_واسينكور_ديسباتشير_بيند` | `waitress.wasyncore.dispatcher.bind` | دالة |
| `ويتريس_واسينكور_ديسباتشير_ديل_تشانيل` | `waitress.wasyncore.dispatcher.del_channel` | دالة |
| `ويتريس_واسينكور_ديسباتشير_ريدابل` | `waitress.wasyncore.dispatcher.readable` | دالة |
| `ويتريس_واسينكور_ديسباتشير_ريكف` | `waitress.wasyncore.dispatcher.recv` | دالة |
| `ويتريس_واسينكور_ديسباتشير_سجل` | `waitress.wasyncore.dispatcher.log` | دالة |
| `ويتريس_واسينكور_ديسباتشير_سجل_معلومات` | `waitress.wasyncore.dispatcher.log_info` | دالة |
| `ويتريس_واسينكور_ديسباتشير_سيند` | `waitress.wasyncore.dispatcher.send` | دالة |
| `ويتريس_واسينكور_ديسباتشير_ضبط_ريوس_ادر` | `waitress.wasyncore.dispatcher.set_reuse_addr` | دالة |
| `ويتريس_واسينكور_ديسباتشير_ضبط_سوكيت` | `waitress.wasyncore.dispatcher.set_socket` | دالة |
| `ويتريس_واسينكور_ديسباتشير_كومباكت_تراسيباك` | `waitress.wasyncore.dispatcher.compact_traceback` | دالة |
| `ويتريس_واسينكور_ديسباتشير_ليستين` | `waitress.wasyncore.dispatcher.listen` | دالة |
| `ويتريس_واسينكور_ديسباتشير_هاندل_أغلق` | `waitress.wasyncore.dispatcher.handle_close` | دالة |
| `ويتريس_واسينكور_ديسباتشير_هاندل_اقرأ` | `waitress.wasyncore.dispatcher.handle_read` | دالة |
| `ويتريس_واسينكور_ديسباتشير_هاندل_اقرأ_يفينت` | `waitress.wasyncore.dispatcher.handle_read_event` | دالة |
| `ويتريس_واسينكور_ديسباتشير_هاندل_اكتب` | `waitress.wasyncore.dispatcher.handle_write` | دالة |
| `ويتريس_واسينكور_ديسباتشير_هاندل_اكتب_يفينت` | `waitress.wasyncore.dispatcher.handle_write_event` | دالة |
| `ويتريس_واسينكور_ديسباتشير_هاندل_اكسيبت` | `waitress.wasyncore.dispatcher.handle_accept` | دالة |
| `ويتريس_واسينكور_ديسباتشير_هاندل_اكسيبتيد` | `waitress.wasyncore.dispatcher.handle_accepted` | دالة |
| `ويتريس_واسينكور_ديسباتشير_هاندل_خطأ` | `waitress.wasyncore.dispatcher.handle_error` | دالة |
| `ويتريس_واسينكور_ديسباتشير_هاندل_كونيكت` | `waitress.wasyncore.dispatcher.handle_connect` | دالة |
| `ويتريس_واسينكور_ديسباتشير_هاندل_كونيكت_يفينت` | `waitress.wasyncore.dispatcher.handle_connect_event` | دالة |
| `ويتريس_واسينكور_ديسباتشير_هاندل_يكسبت` | `waitress.wasyncore.dispatcher.handle_expt` | دالة |
| `ويتريس_واسينكور_ديسباتشير_هاندل_يكسبت_يفينت` | `waitress.wasyncore.dispatcher.handle_expt_event` | دالة |
| `ويتريس_واسينكور_ديسباتشير_وريتابل` | `waitress.wasyncore.dispatcher.writable` | دالة |
| `ويتريس_واسينكور_ريدوريت` | `waitress.wasyncore.readwrite` | دالة |
| `ويتريس_واسينكور_كومباكت_تراسيباك` | `waitress.wasyncore.compact_traceback` | دالة |
| `ويتريس_واسينكور_لوب` | `waitress.wasyncore.loop` | دالة |
| `ويتريس_واسينكور_ملف_ديسباتشير` | `waitress.wasyncore.file_dispatcher` | دالة |
| `ويتريس_واسينكور_ملف_ديسباتشير_ضبط_ملف` | `waitress.wasyncore.file_dispatcher.set_file` | دالة |
| `ويتريس_واسينكور_ملف_غلاف` | `waitress.wasyncore.file_wrapper` | دالة |
| `ويتريس_واسينكور_ملف_غلاف_أغلق` | `waitress.wasyncore.file_wrapper.close` | دالة |
| `ويتريس_واسينكور_ملف_غلاف_اقرأ` | `waitress.wasyncore.file_wrapper.read` | دالة |
| `ويتريس_واسينكور_ملف_غلاف_اكتب` | `waitress.wasyncore.file_wrapper.write` | دالة |
| `ويتريس_واسينكور_ملف_غلاف_جيتسوكوبت` | `waitress.wasyncore.file_wrapper.getsockopt` | دالة |
| `ويتريس_واسينكور_ملف_غلاف_ريكف` | `waitress.wasyncore.file_wrapper.recv` | دالة |
| `ويتريس_واسينكور_ملف_غلاف_سيند` | `waitress.wasyncore.file_wrapper.send` | دالة |
| `ويتريس_واسينكور_ملف_غلاف_فيلينو` | `waitress.wasyncore.file_wrapper.fileno` | دالة |
| `ويتريس_واسينكور_يكسيت_نو` | `waitress.wasyncore.ExitNow` | دالة |
| `ويتريس_وتيليتيس_اربط` | `waitress.utilities.join` | دالة |
| `ويتريس_وتيليتيس_باد_ريكويست` | `waitress.utilities.BadRequest` | دالة |
| `ويتريس_وتيليتيس_بارس_هتب_تاريخ` | `waitress.utilities.parse_http_date` | دالة |
| `ويتريس_وتيليتيس_بويلد_هتب_تاريخ` | `waitress.utilities.build_http_date` | دالة |
| `ويتريس_وتيليتيس_جد_داوبل_نيولين` | `waitress.utilities.find_double_newline` | دالة |
| `ويتريس_وتيليتيس_جمّع` | `waitress.utilities.group` | دالة |
| `ويتريس_وتيليتيس_خطأ` | `waitress.utilities.Error` | دالة |
| `ويتريس_وتيليتيس_خطأ_إلى_ريسبونس` | `waitress.utilities.Error.to_response` | دالة |
| `ويتريس_وتيليتيس_خطأ_وسجي_ريسبونس` | `waitress.utilities.Error.wsgi_response` | دالة |
| `ويتريس_وتيليتيس_ريكويست_هيدير_فيلدس_تو_لارج` | `waitress.utilities.RequestHeaderFieldsTooLarge` | دالة |
| `ويتريس_وتيليتيس_ريكويست_ينتيتي_تو_لارج` | `waitress.utilities.RequestEntityTooLarge` | دالة |
| `ويتريس_وتيليتيس_سيرفير_نوت_يمبليمينتيد` | `waitress.utilities.ServerNotImplemented` | دالة |
| `ويتريس_وتيليتيس_كلينوب_ونيكس_سوكيت` | `waitress.utilities.cleanup_unix_socket` | دالة |
| `ويتريس_وتيليتيس_كونكات` | `waitress.utilities.concat` | دالة |
| `ويتريس_وتيليتيس_ونباك_رفك_822` | `waitress.utilities.unpack_rfc822` | دالة |
| `ويتريس_وتيليتيس_ونباك_رفك_850` | `waitress.utilities.unpack_rfc850` | دالة |
| `ويتريس_وتيليتيس_وندكوت` | `waitress.utilities.undquote` | دالة |
| `ويتريس_وتيليتيس_ينتيرنال_سيرفير_خطأ` | `waitress.utilities.InternalServerError` | دالة |
| `ويتريس_ادجوستمينتس_HAS_IPV6` | `waitress.adjustments.HAS_IPV6` | ثابت |
| `ويتريس_ادجوستمينتس_WIN` | `waitress.adjustments.WIN` | ثابت |
| `ويتريس_بوفيرس_COPY_BYTES` | `waitress.buffers.COPY_BYTES` | ثابت |
| `ويتريس_بوفيرس_ستربوف_LIMIT` | `waitress.buffers.STRBUF_LIMIT` | ثابت |
| `ويتريس_رفك_7230_BWS` | `waitress.rfc7230.BWS` | ثابت |
| `ويتريس_رفك_7230_CHUNK_EXT` | `waitress.rfc7230.CHUNK_EXT` | ثابت |
| `ويتريس_رفك_7230_CHUNK_EXT_NAME` | `waitress.rfc7230.CHUNK_EXT_NAME` | ثابت |
| `ويتريس_رفك_7230_CHUNK_EXT_VAL` | `waitress.rfc7230.CHUNK_EXT_VAL` | ثابت |
| `ويتريس_رفك_7230_DIGIT` | `waitress.rfc7230.DIGIT` | ثابت |
| `ويتريس_رفك_7230_FIELD_VALUE` | `waitress.rfc7230.FIELD_VALUE` | ثابت |
| `ويتريس_رفك_7230_FIELD_VCHAR` | `waitress.rfc7230.FIELD_VCHAR` | ثابت |
| `ويتريس_رفك_7230_FIELD_كونتينت` | `waitress.rfc7230.FIELD_CONTENT` | ثابت |
| `ويتريس_رفك_7230_OBS_TEXT` | `waitress.rfc7230.OBS_TEXT` | ثابت |
| `ويتريس_رفك_7230_OWS` | `waitress.rfc7230.OWS` | ثابت |
| `ويتريس_رفك_7230_RWS` | `waitress.rfc7230.RWS` | ثابت |
| `ويتريس_رفك_7230_TCHAR` | `waitress.rfc7230.TCHAR` | ثابت |
| `ويتريس_رفك_7230_TOKEN` | `waitress.rfc7230.TOKEN` | ثابت |
| `ويتريس_رفك_7230_VCHAR` | `waitress.rfc7230.VCHAR` | ثابت |
| `ويتريس_رفك_7230_WS` | `waitress.rfc7230.WS` | ثابت |
| `ويتريس_رفك_7230_قدتيكست` | `waitress.rfc7230.QDTEXT` | ثابت |
| `ويتريس_رفك_7230_كوتيد_PAIR` | `waitress.rfc7230.QUOTED_PAIR` | ثابت |
| `ويتريس_رفك_7230_كوتيد_نص` | `waitress.rfc7230.QUOTED_STRING` | ثابت |
| `ويتريس_رفك_7230_هيكسديج` | `waitress.rfc7230.HEXDIG` | ثابت |
| `ويتريس_رونير_HELP` | `waitress.runner.HELP` | ثابت |
| `ويتريس_سيرفير_IPV6_ف6ونلي` | `waitress.server.IPV6_V6ONLY` | ثابت |
| `ويتريس_سيرفير_يبروتو_IPV6` | `waitress.server.IPPROTO_IPV6` | ثابت |
| `ويتريس_كومبات_HAS_IPV6` | `waitress.compat.HAS_IPV6` | ثابت |
| `ويتريس_كومبات_IPV6_ف6ونلي` | `waitress.compat.IPV6_V6ONLY` | ثابت |
| `ويتريس_كومبات_WIN` | `waitress.compat.WIN` | ثابت |
| `ويتريس_كومبات_ماكسينت` | `waitress.compat.MAXINT` | ثابت |
| `ويتريس_كومبات_يبروتو_IPV6` | `waitress.compat.IPPROTO_IPV6` | ثابت |
| `ويتريس_واسينكور_EBADF` | `waitress.wasyncore.EBADF` | ثابت |
| `ويتريس_واسينكور_EINTR` | `waitress.wasyncore.EINTR` | ثابت |
| `ويتريس_واسينكور_EPIPE` | `waitress.wasyncore.EPIPE` | ثابت |
| `ويتريس_واسينكور_يجين` | `waitress.wasyncore.EAGAIN` | ثابت |
| `ويتريس_واسينكور_يشوتدون` | `waitress.wasyncore.ESHUTDOWN` | ثابت |
| `ويتريس_واسينكور_يكونابورتيد` | `waitress.wasyncore.ECONNABORTED` | ثابت |
| `ويتريس_واسينكور_يكونريسيت` | `waitress.wasyncore.ECONNRESET` | ثابت |
| `ويتريس_واسينكور_ينوتكون` | `waitress.wasyncore.ENOTCONN` | ثابت |
| `ويتريس_واسينكور_يواولدبلوك` | `waitress.wasyncore.EWOULDBLOCK` | ثابت |

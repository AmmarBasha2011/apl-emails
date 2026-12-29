Last updated: 2026-12-04

# مكتبة emails للغة APL

مكتبة emails للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `emails`.

## التثبيت

```
عمار مكتبة تحميل emails
```

أو من داخل مشروعك:

```apl
استورد emails
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `emails`، فلازم تكون متسطبة:

```
pip install emails
```

## الكلمات اللي بتضيفها

**235 عنصراً عربياً** (الدوال: 226، الثوابت: 9).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `يميلس_باكيند_ريسبونس_SMTP_ريسبونس` | `emails.backend.response.SMTPResponse` | دالة |
| `يميلس_باكيند_ريسبونس_SMTP_ريسبونس_ضبط_ستاتوس` | `emails.backend.response.SMTPResponse.set_status` | دالة |
| `يميلس_باكيند_ريسبونس_ريسبونس` | `emails.backend.response.Response` | دالة |
| `يميلس_باكيند_ريسبونس_ريسبونس_ريس_يف_نيديد` | `emails.backend.response.Response.raise_if_needed` | دالة |
| `يميلس_باكيند_ريسبونس_ريسبونس_ضبط_استثناء` | `emails.backend.response.Response.set_exception` | دالة |
| `يميلس_باكيند_سمتب_باكيند_SMTP_باكيند` | `emails.backend.smtp.backend.SMTPBackend` | دالة |
| `يميلس_باكيند_سمتب_باكيند_SMTP_باكيند_أغلق` | `emails.backend.smtp.backend.SMTPBackend.close` | دالة |
| `يميلس_باكيند_سمتب_باكيند_SMTP_باكيند_إعادة_محاولة_عند_ديسكونيكت` | `emails.backend.smtp.backend.SMTPBackend.retry_on_disconnect` | دالة |
| `يميلس_باكيند_سمتب_باكيند_SMTP_باكيند_جلب_كلينت` | `emails.backend.smtp.backend.SMTPBackend.get_client` | دالة |
| `يميلس_باكيند_سمتب_باكيند_SMTP_باكيند_سيندميل` | `emails.backend.smtp.backend.SMTPBackend.sendmail` | دالة |
| `يميلس_باكيند_سمتب_باكيند_SMTP_باكيند_ماك_ريسبونس` | `emails.backend.smtp.backend.SMTPBackend.make_response` | دالة |
| `يميلس_باكيند_سمتب_كلينت_SMTP_كلينت_ويث_ريسبونس` | `emails.backend.smtp.client.SMTPClientWithResponse` | دالة |
| `يميلس_باكيند_سمتب_كلينت_SMTP_كلينت_ويث_ريسبونس_SSL` | `emails.backend.smtp.client.SMTPClientWithResponse_SSL` | دالة |
| `يميلس_باكيند_سمتب_كلينت_SMTP_كلينت_ويث_ريسبونس_SSL_سيندميل` | `emails.backend.smtp.client.SMTPClientWithResponse_SSL.sendmail` | دالة |
| `يميلس_باكيند_سمتب_كلينت_SMTP_كلينت_ويث_ريسبونس_SSL_كويت` | `emails.backend.smtp.client.SMTPClientWithResponse_SSL.quit` | دالة |
| `يميلس_باكيند_سمتب_كلينت_SMTP_كلينت_ويث_ريسبونس_سيندميل` | `emails.backend.smtp.client.SMTPClientWithResponse.sendmail` | دالة |
| `يميلس_باكيند_سمتب_كلينت_SMTP_كلينت_ويث_ريسبونس_كويت` | `emails.backend.smtp.client.SMTPClientWithResponse.quit` | دالة |
| `يميلس_باكيند_سمتب_كلينت_SMTP_كلينت_ويث_ريسبونس_ينيتياليز` | `emails.backend.smtp.client.SMTPClientWithResponse.initialize` | دالة |
| `يميلس_باكيند_سمتب_يكسيبتيونس_SMTP_كونيكت_نيتورك_خطأ` | `emails.backend.smtp.exceptions.SMTPConnectNetworkError` | دالة |
| `يميلس_باكيند_سمتب_يكسيبتيونس_SMTP_كونيكت_نيتورك_خطأ_فروم_يويرور` | `emails.backend.smtp.exceptions.SMTPConnectNetworkError.from_ioerror` | دالة |
| `يميلس_باكيند_سمتب_يو_باكيند_اسينك_SMTP_باكيند` | `emails.backend.smtp.aio_backend.AsyncSMTPBackend` | دالة |
| `يميلس_باكيند_سمتب_يو_باكيند_اسينك_SMTP_باكيند_أغلق` | `emails.backend.smtp.aio_backend.AsyncSMTPBackend.close` | دالة |
| `يميلس_باكيند_سمتب_يو_باكيند_اسينك_SMTP_باكيند_جلب_كلينت` | `emails.backend.smtp.aio_backend.AsyncSMTPBackend.get_client` | دالة |
| `يميلس_باكيند_سمتب_يو_باكيند_اسينك_SMTP_باكيند_سيندميل` | `emails.backend.smtp.aio_backend.AsyncSMTPBackend.sendmail` | دالة |
| `يميلس_باكيند_سمتب_يو_باكيند_اسينك_SMTP_باكيند_ماك_ريسبونس` | `emails.backend.smtp.aio_backend.AsyncSMTPBackend.make_response` | دالة |
| `يميلس_باكيند_سمتب_يو_كلينت_اسينك_SMTP_كلينت_ويث_ريسبونس` | `emails.backend.smtp.aio_client.AsyncSMTPClientWithResponse` | دالة |
| `يميلس_باكيند_سمتب_يو_كلينت_اسينك_SMTP_كلينت_ويث_ريسبونس_سيندميل` | `emails.backend.smtp.aio_client.AsyncSMTPClientWithResponse.sendmail` | دالة |
| `يميلس_باكيند_سمتب_يو_كلينت_اسينك_SMTP_كلينت_ويث_ريسبونس_كويت` | `emails.backend.smtp.aio_client.AsyncSMTPClientWithResponse.quit` | دالة |
| `يميلس_باكيند_سمتب_يو_كلينت_اسينك_SMTP_كلينت_ويث_ريسبونس_ينيتياليز` | `emails.backend.smtp.aio_client.AsyncSMTPClientWithResponse.initialize` | دالة |
| `يميلس_باكيند_فاكتوري_سيمبل_قاموس_2_نص` | `emails.backend.factory.simple_dict2str` | دالة |
| `يميلس_باكيند_فاكتوري_وبجيكت_فاكتوري` | `emails.backend.factory.ObjectFactory` | دالة |
| `يميلس_باكيند_فاكتوري_وبجيكت_فاكتوري_ينفاليدات` | `emails.backend.factory.ObjectFactory.invalidate` | دالة |
| `يميلس_باكيند_ينميموري_ين_ميموري_باكيند` | `emails.backend.inmemory.InMemoryBackend` | دالة |
| `يميلس_باكيند_ينميموري_ين_ميموري_باكيند_سيندميل` | `emails.backend.inmemory.InMemoryBackend.sendmail` | دالة |
| `يميلس_ترانسفورمير_HTML_بارسير` | `emails.transformer.HTMLParser` | دالة |
| `يميلس_ترانسفورمير_HTML_بارسير_أضف_كونتينت_نوع_ميتا` | `emails.transformer.HTMLParser.add_content_type_meta` | دالة |
| `يميلس_ترانسفورمير_HTML_بارسير_إلى_نص` | `emails.transformer.HTMLParser.to_string` | دالة |
| `يميلس_ترانسفورمير_HTML_بارسير_ابلي_إلى_لينكس` | `emails.transformer.HTMLParser.apply_to_links` | دالة |
| `يميلس_ترانسفورمير_HTML_بارسير_ابلي_إلى_يماجيس` | `emails.transformer.HTMLParser.apply_to_images` | دالة |
| `يميلس_ترانسفورمير_HTML_بارسير_ساف` | `emails.transformer.HTMLParser.save` | دالة |
| `يميلس_ترانسفورمير_أساس_ترانسفورمير` | `emails.transformer.BaseTransformer` | دالة |
| `يميلس_ترانسفورمير_أساس_ترانسفورمير_اتريبوت_قيمة` | `emails.transformer.BaseTransformer.attribute_value` | دالة |
| `يميلس_ترانسفورمير_أساس_ترانسفورمير_احذف_ونساف_تاجس` | `emails.transformer.BaseTransformer.remove_unsafe_tags` | دالة |
| `يميلس_ترانسفورمير_أساس_ترانسفورمير_جلب_ابسولوت_ورل` | `emails.transformer.BaseTransformer.get_absolute_url` | دالة |
| `يميلس_ترانسفورمير_أساس_ترانسفورمير_جلب_بريميلير` | `emails.transformer.BaseTransformer.get_premailer` | دالة |
| `يميلس_ترانسفورمير_أساس_ترانسفورمير_حمّل_اند_ترانسفورم` | `emails.transformer.BaseTransformer.load_and_transform` | دالة |
| `يميلس_ترانسفورمير_أساس_ترانسفورمير_سينتشرونيز_ينلين_يماجيس` | `emails.transformer.BaseTransformer.synchronize_inline_images` | دالة |
| `يميلس_ترانسفورمير_أساس_ترانسفورمير_ماك_كل_يماجيس_ينلين` | `emails.transformer.BaseTransformer.make_all_images_inline` | دالة |
| `يميلس_ترانسفورمير_ترانسفورمير` | `emails.transformer.Transformer` | دالة |
| `يميلس_ترانسفورمير_لوكال_بريميلير` | `emails.transformer.LocalPremailer` | دالة |
| `يميلس_ترانسفورمير_ميساج_ترانسفورمير` | `emails.transformer.MessageTransformer` | دالة |
| `يميلس_ترانسفورمير_ميساج_ترانسفورمير_ساف` | `emails.transformer.MessageTransformer.save` | دالة |
| `يميلس_تيمبلات_أساس_أساس_تيمبلات` | `emails.template.base.BaseTemplate` | دالة |
| `يميلس_تيمبلات_أساس_أساس_تيمبلات_ريندير` | `emails.template.base.BaseTemplate.render` | دالة |
| `يميلس_تيمبلات_أساس_أساس_تيمبلات_ضبط_تيمبلات_نص` | `emails.template.base.BaseTemplate.set_template_text` | دالة |
| `يميلس_تيمبلات_أساس_أساس_تيمبلات_كومبيل_تيمبلات` | `emails.template.base.BaseTemplate.compile_template` | دالة |
| `يميلس_تيمبلات_أساس_نص_تيمبلات` | `emails.template.base.StringTemplate` | دالة |
| `يميلس_تيمبلات_أساس_نص_تيمبلات_ريندير` | `emails.template.base.StringTemplate.render` | دالة |
| `يميلس_تيمبلات_أساس_نص_تيمبلات_كومبيل_تيمبلات` | `emails.template.base.StringTemplate.compile_template` | دالة |
| `يميلس_تيمبلات_جينجا_تيمبلات_جينجا_تيمبلات` | `emails.template.jinja_template.JinjaTemplate` | دالة |
| `يميلس_تيمبلات_جينجا_تيمبلات_جينجا_تيمبلات_ريندير` | `emails.template.jinja_template.JinjaTemplate.render` | دالة |
| `يميلس_تيمبلات_جينجا_تيمبلات_جينجا_تيمبلات_كومبيل_تيمبلات` | `emails.template.jinja_template.JinjaTemplate.compile_template` | دالة |
| `يميلس_تيمبلات_ماكو_تيمبلات_ماكو_تيمبلات` | `emails.template.mako_template.MakoTemplate` | دالة |
| `يميلس_تيمبلات_ماكو_تيمبلات_ماكو_تيمبلات_ريندير` | `emails.template.mako_template.MakoTemplate.render` | دالة |
| `يميلس_تيمبلات_ماكو_تيمبلات_ماكو_تيمبلات_كومبيل_تيمبلات` | `emails.template.mako_template.MakoTemplate.compile_template` | دالة |
| `يميلس_دجانجو_دجانجو_ميساج` | `emails.django.DjangoMessage` | دالة |
| `يميلس_دجانجو_دجانجو_ميساج_ميكسين` | `emails.django.DjangoMessageMixin` | دالة |
| `يميلس_دجانجو_دجانجو_ميساج_ميكسين_ريسيبينتس` | `emails.django.DjangoMessageMixin.recipients` | دالة |
| `يميلس_دجانجو_دجانجو_ميساج_ميكسين_سيند` | `emails.django.DjangoMessageMixin.send` | دالة |
| `يميلس_ستور_ستور_ملف_ستور` | `emails.store.store.FileStore` | دالة |
| `يميلس_ستور_ستور_ميموري_ملف_ستور` | `emails.store.store.MemoryFileStore` | دالة |
| `يميلس_ستور_ستور_ميموري_ملف_ستور_أضف` | `emails.store.store.MemoryFileStore.add` | دالة |
| `يميلس_ستور_ستور_ميموري_ملف_ستور_احذف` | `emails.store.store.MemoryFileStore.remove` | دالة |
| `يميلس_ستور_ستور_ميموري_ملف_ستور_اس_قاموس` | `emails.store.store.MemoryFileStore.as_dict` | دالة |
| `يميلس_ستور_ستور_ميموري_ملف_ستور_حسب_فيلينام` | `emails.store.store.MemoryFileStore.by_filename` | دالة |
| `يميلس_ستور_ستور_ميموري_ملف_ستور_حسب_وري` | `emails.store.store.MemoryFileStore.by_uri` | دالة |
| `يميلس_ستور_ستور_ميموري_ملف_ستور_فريد_فيلينام` | `emails.store.store.MemoryFileStore.unique_filename` | دالة |
| `يميلس_ستور_ستور_ميموري_ملف_ستور_مفاتيح` | `emails.store.store.MemoryFileStore.keys` | دالة |
| `يميلس_ستور_ملف_أساس_ملف` | `emails.store.file.BaseFile` | دالة |
| `يميلس_ستور_ملف_أساس_ملف_اس_قاموس` | `emails.store.file.BaseFile.as_dict` | دالة |
| `يميلس_ستور_ملف_أساس_ملف_جلب_بيانات` | `emails.store.file.BaseFile.get_data` | دالة |
| `يميلس_ستور_ملف_أساس_ملف_جلب_فيلينام` | `emails.store.file.BaseFile.get_filename` | دالة |
| `يميلس_ستور_ملف_أساس_ملف_جلب_كونتينت_ديسبوسيتيون` | `emails.store.file.BaseFile.get_content_disposition` | دالة |
| `يميلس_ستور_ملف_أساس_ملف_جلب_ميم_نوع` | `emails.store.file.BaseFile.get_mime_type` | دالة |
| `يميلس_ستور_ملف_أساس_ملف_جلب_وري` | `emails.store.file.BaseFile.get_uri` | دالة |
| `يميلس_ستور_ملف_أساس_ملف_ريسيت_ميم` | `emails.store.file.BaseFile.reset_mime` | دالة |
| `يميلس_ستور_ملف_أساس_ملف_ضبط_بيانات` | `emails.store.file.BaseFile.set_data` | دالة |
| `يميلس_ستور_ملف_أساس_ملف_ضبط_فيلينام` | `emails.store.file.BaseFile.set_filename` | دالة |
| `يميلس_ستور_ملف_أساس_ملف_ضبط_كونتينت_ديسبوسيتيون` | `emails.store.file.BaseFile.set_content_disposition` | دالة |
| `يميلس_ستور_ملف_أساس_ملف_ضبط_وري` | `emails.store.file.BaseFile.set_uri` | دالة |
| `يميلس_ستور_ملف_أساس_ملف_فيتش` | `emails.store.file.BaseFile.fetch` | دالة |
| `يميلس_ستور_ملف_فيكس_كونتينت_نوع` | `emails.store.file.fix_content_type` | دالة |
| `يميلس_ستور_ملف_كسول_HTTP_ملف` | `emails.store.file.LazyHTTPFile` | دالة |
| `يميلس_ستور_ملف_كسول_HTTP_ملف_جلب_بيانات` | `emails.store.file.LazyHTTPFile.get_data` | دالة |
| `يميلس_ستور_ملف_كسول_HTTP_ملف_ضبط_بيانات` | `emails.store.file.LazyHTTPFile.set_data` | دالة |
| `يميلس_ستور_ملف_كسول_HTTP_ملف_فيتش` | `emails.store.file.LazyHTTPFile.fetch` | دالة |
| `يميلس_سيجنيرس_DKIM_سيجنير` | `emails.signers.DKIMSigner` | دالة |
| `يميلس_سيجنيرس_DKIM_سيجنير_جلب_سيجن_بايتات` | `emails.signers.DKIMSigner.get_sign_bytes` | دالة |
| `يميلس_سيجنيرس_DKIM_سيجنير_جلب_سيجن_نص` | `emails.signers.DKIMSigner.get_sign_string` | دالة |
| `يميلس_سيجنيرس_DKIM_سيجنير_جلب_سيجن_هيدير` | `emails.signers.DKIMSigner.get_sign_header` | دالة |
| `يميلس_سيجنيرس_DKIM_سيجنير_سيجن_ميساج` | `emails.signers.DKIMSigner.sign_message` | دالة |
| `يميلس_سيجنيرس_DKIM_سيجنير_سيجن_ميساج_بايتات` | `emails.signers.DKIMSigner.sign_message_bytes` | دالة |
| `يميلس_سيجنيرس_DKIM_سيجنير_سيجن_ميساج_نص` | `emails.signers.DKIMSigner.sign_message_string` | دالة |
| `يميلس_لودير_حمّل_خطأ` | `emails.loader.LoadError` | دالة |
| `يميلس_لودير_فروم_اضمم` | `emails.loader.from_zip` | دالة |
| `يميلس_لودير_فروم_ديريكتوري` | `emails.loader.from_directory` | دالة |
| `يميلس_لودير_فروم_رفك_822` | `emails.loader.from_rfc822` | دالة |
| `يميلس_لودير_فروم_ملف` | `emails.loader.from_file` | دالة |
| `يميلس_لودير_فروم_هتمل` | `emails.loader.from_html` | دالة |
| `يميلس_لودير_فروم_ورل` | `emails.loader.from_url` | دالة |
| `يميلس_لودير_فهرس_ملف_نوت_فاوند` | `emails.loader.IndexFileNotFound` | دالة |
| `يميلس_لودير_لوكال_ستور_أساس_لودير` | `emails.loader.local_store.BaseLoader` | دالة |
| `يميلس_لودير_لوكال_ستور_أساس_لودير_جد_فهرس_ملف` | `emails.loader.local_store.BaseLoader.find_index_file` | دالة |
| `يميلس_لودير_لوكال_ستور_أساس_لودير_جد_فهرس_نص` | `emails.loader.local_store.BaseLoader.find_index_text` | دالة |
| `يميلس_لودير_لوكال_ستور_أساس_لودير_جد_فهرس_هتمل` | `emails.loader.local_store.BaseLoader.find_index_html` | دالة |
| `يميلس_لودير_لوكال_ستور_أساس_لودير_جلب_ملف` | `emails.loader.local_store.BaseLoader.get_file` | دالة |
| `يميلس_لودير_لوكال_ستور_أساس_لودير_قائمة_فيليس` | `emails.loader.local_store.BaseLoader.list_files` | دالة |
| `يميلس_لودير_لوكال_ستور_أساس_لودير_كونتينت` | `emails.loader.local_store.BaseLoader.content` | دالة |
| `يميلس_لودير_لوكال_ستور_اضمم_لودير` | `emails.loader.local_store.ZipLoader` | دالة |
| `يميلس_لودير_لوكال_ستور_اضمم_لودير_جلب_ملف` | `emails.loader.local_store.ZipLoader.get_file` | دالة |
| `يميلس_لودير_لوكال_ستور_اضمم_لودير_قائمة_فيليس` | `emails.loader.local_store.ZipLoader.list_files` | دالة |
| `يميلس_لودير_لوكال_ستور_افتح_يف_يكسيستس` | `emails.loader.local_store.open_if_exists` | دالة |
| `يميلس_لودير_لوكال_ستور_قسّم_تيمبلات_مسار` | `emails.loader.local_store.split_template_path` | دالة |
| `يميلس_لودير_لوكال_ستور_مسج_لودير` | `emails.loader.local_store.MsgLoader` | دالة |
| `يميلس_لودير_لوكال_ستور_مسج_لودير_أضف_اتاتشمينت_جزء` | `emails.loader.local_store.MsgLoader.add_attachment_part` | دالة |
| `يميلس_لودير_لوكال_ستور_مسج_لودير_أضف_نص_جزء` | `emails.loader.local_store.MsgLoader.add_text_part` | دالة |
| `يميلس_لودير_لوكال_ستور_مسج_لودير_أضف_هتمل_جزء` | `emails.loader.local_store.MsgLoader.add_html_part` | دالة |
| `يميلس_لودير_لوكال_ستور_مسج_لودير_انسخ_هيدير_إلى_ميساج` | `emails.loader.local_store.MsgLoader.copy_header_to_message` | دالة |
| `يميلس_لودير_لوكال_ستور_مسج_لودير_انسخ_هيديرس_إلى_ميساج` | `emails.loader.local_store.MsgLoader.copy_headers_to_message` | دالة |
| `يميلس_لودير_لوكال_ستور_مسج_لودير_بارس` | `emails.loader.local_store.MsgLoader.parse` | دالة |
| `يميلس_لودير_لوكال_ستور_مسج_لودير_جلب_ملف` | `emails.loader.local_store.MsgLoader.get_file` | دالة |
| `يميلس_لودير_لوكال_ستور_مسج_لودير_ديكود_ادريس_هيدير_قيمة` | `emails.loader.local_store.MsgLoader.decode_address_header_value` | دالة |
| `يميلس_لودير_لوكال_ستور_مسج_لودير_ديكود_نص` | `emails.loader.local_store.MsgLoader.decode_text` | دالة |
| `يميلس_لودير_لوكال_ستور_مسج_لودير_ديكود_هيدير_قيمة` | `emails.loader.local_store.MsgLoader.decode_header_value` | دالة |
| `يميلس_لودير_لوكال_ستور_مسج_لودير_صفّي_هيدير` | `emails.loader.local_store.MsgLoader.filter_header` | دالة |
| `يميلس_لودير_لوكال_ستور_مسج_لودير_قائمة_فيليس` | `emails.loader.local_store.MsgLoader.list_files` | دالة |
| `يميلس_لودير_لوكال_ستور_مسج_لودير_كلين_كونتينت_يد` | `emails.loader.local_store.MsgLoader.clean_content_id` | دالة |
| `يميلس_لودير_لوكال_ستور_مسج_لودير_يكستراكت_جزء_نص` | `emails.loader.local_store.MsgLoader.extract_part_text` | دالة |
| `يميلس_لودير_لوكال_ستور_ملف_سيستيم_لودير` | `emails.loader.local_store.FileSystemLoader` | دالة |
| `يميلس_لودير_لوكال_ستور_ملف_سيستيم_لودير_جلب_ملف` | `emails.loader.local_store.FileSystemLoader.get_file` | دالة |
| `يميلس_لودير_لوكال_ستور_ملف_سيستيم_لودير_قائمة_فيليس` | `emails.loader.local_store.FileSystemLoader.list_files` | دالة |
| `يميلس_لودير_لوكال_ستور_ملف_نوت_فاوند` | `emails.loader.local_store.FileNotFound` | دالة |
| `يميلس_لودير_هيلبيرس_جويس_تشارسيت` | `emails.loader.helpers.guess_charset` | دالة |
| `يميلس_لودير_هيلبيرس_جويس_نص_تشارسيت` | `emails.loader.helpers.guess_text_charset` | دالة |
| `يميلس_لودير_هيلبيرس_جويس_هتمل_تشارسيت` | `emails.loader.helpers.guess_html_charset` | دالة |
| `يميلس_لودير_هيلبيرس_ديكود_نص` | `emails.loader.helpers.decode_text` | دالة |
| `يميلس_لودير_هيلبيرس_ري_روليس` | `emails.loader.helpers.ReRules` | دالة |
| `يميلس_لودير_ينفاليد_هتمل_ملف` | `emails.loader.InvalidHtmlFile` | دالة |
| `يميلس_ميساج_أساس_ميساج` | `emails.message.BaseMessage` | دالة |
| `يميلس_ميساج_أساس_ميساج_اتاتش` | `emails.message.BaseMessage.attach` | دالة |
| `يميلس_ميساج_أساس_ميساج_جلب_بك` | `emails.message.BaseMessage.get_bcc` | دالة |
| `يميلس_ميساج_أساس_ميساج_جلب_تاريخ` | `emails.message.BaseMessage.get_date` | دالة |
| `يميلس_ميساج_أساس_ميساج_جلب_ريبلي_إلى` | `emails.message.BaseMessage.get_reply_to` | دالة |
| `يميلس_ميساج_أساس_ميساج_جلب_ريسيبينتس_يميلس` | `emails.message.BaseMessage.get_recipients_emails` | دالة |
| `يميلس_ميساج_أساس_ميساج_جلب_سوبجيكت` | `emails.message.BaseMessage.get_subject` | دالة |
| `يميلس_ميساج_أساس_ميساج_جلب_ك` | `emails.message.BaseMessage.get_cc` | دالة |
| `يميلس_ميساج_أساس_ميساج_جلب_ميل_إلى` | `emails.message.BaseMessage.get_mail_to` | دالة |
| `يميلس_ميساج_أساس_ميساج_جلب_ميل_فروم` | `emails.message.BaseMessage.get_mail_from` | دالة |
| `يميلس_ميساج_أساس_ميساج_جلب_نص` | `emails.message.BaseMessage.get_text` | دالة |
| `يميلس_ميساج_أساس_ميساج_جلب_هتمل` | `emails.message.BaseMessage.get_html` | دالة |
| `يميلس_ميساج_أساس_ميساج_ريندير` | `emails.message.BaseMessage.render` | دالة |
| `يميلس_ميساج_أساس_ميساج_ضبط_بك` | `emails.message.BaseMessage.set_bcc` | دالة |
| `يميلس_ميساج_أساس_ميساج_ضبط_تاريخ` | `emails.message.BaseMessage.set_date` | دالة |
| `يميلس_ميساج_أساس_ميساج_ضبط_ريبلي_إلى` | `emails.message.BaseMessage.set_reply_to` | دالة |
| `يميلس_ميساج_أساس_ميساج_ضبط_سوبجيكت` | `emails.message.BaseMessage.set_subject` | دالة |
| `يميلس_ميساج_أساس_ميساج_ضبط_ك` | `emails.message.BaseMessage.set_cc` | دالة |
| `يميلس_ميساج_أساس_ميساج_ضبط_ميل_إلى` | `emails.message.BaseMessage.set_mail_to` | دالة |
| `يميلس_ميساج_أساس_ميساج_ضبط_ميل_فروم` | `emails.message.BaseMessage.set_mail_from` | دالة |
| `يميلس_ميساج_أساس_ميساج_ضبط_نص` | `emails.message.BaseMessage.set_text` | دالة |
| `يميلس_ميساج_أساس_ميساج_ضبط_هتمل` | `emails.message.BaseMessage.set_html` | دالة |
| `يميلس_ميساج_أساس_ميساج_ضبط_هيديرس` | `emails.message.BaseMessage.set_headers` | دالة |
| `يميلس_ميساج_دجانجو_ميساج_بروكسي` | `emails.message.DjangoMessageProxy` | دالة |
| `يميلس_ميساج_دجانجو_ميساج_بروكسي_ريسيبينتس` | `emails.message.DjangoMessageProxy.recipients` | دالة |
| `يميلس_ميساج_دجانجو_ميساج_بروكسي_ميساج` | `emails.message.DjangoMessageProxy.message` | دالة |
| `يميلس_ميساج_ميساج` | `emails.message.Message` | دالة |
| `يميلس_ميساج_ميساج_بويلد_ميكسين` | `emails.message.MessageBuildMixin` | دالة |
| `يميلس_ميساج_ميساج_بويلد_ميكسين_اس_بايتات` | `emails.message.MessageBuildMixin.as_bytes` | دالة |
| `يميلس_ميساج_ميساج_بويلد_ميكسين_اس_ميساج` | `emails.message.MessageBuildMixin.as_message` | دالة |
| `يميلس_ميساج_ميساج_بويلد_ميكسين_اس_نص` | `emails.message.MessageBuildMixin.as_string` | دالة |
| `يميلس_ميساج_ميساج_بويلد_ميكسين_بويلد_ميساج` | `emails.message.MessageBuildMixin.build_message` | دالة |
| `يميلس_ميساج_ميساج_بويلد_ميكسين_ضبط_هيدير` | `emails.message.MessageBuildMixin.set_header` | دالة |
| `يميلس_ميساج_ميساج_بويلد_ميكسين_ميساج` | `emails.message.MessageBuildMixin.message` | دالة |
| `يميلس_ميساج_ميساج_بويلد_ميكسين_ينكود_ادريس_هيدير` | `emails.message.MessageBuildMixin.encode_address_header` | دالة |
| `يميلس_ميساج_ميساج_بويلد_ميكسين_ينكود_اسم_هيدير` | `emails.message.MessageBuildMixin.encode_name_header` | دالة |
| `يميلس_ميساج_ميساج_بويلد_ميكسين_ينكود_هيدير` | `emails.message.MessageBuildMixin.encode_header` | دالة |
| `يميلس_ميساج_ميساج_ترانسفورمير_ميكسين` | `emails.message.MessageTransformerMixin` | دالة |
| `يميلس_ميساج_ميساج_ترانسفورمير_ميكسين_إنشاء_ترانسفورمير` | `emails.message.MessageTransformerMixin.create_transformer` | دالة |
| `يميلس_ميساج_ميساج_ترانسفورمير_ميكسين_ترانسفورم` | `emails.message.MessageTransformerMixin.transform` | دالة |
| `يميلس_ميساج_ميساج_ترانسفورمير_ميكسين_ديستروي_ترانسفورمير` | `emails.message.MessageTransformerMixin.destroy_transformer` | دالة |
| `يميلس_ميساج_ميساج_ترانسفورمير_ميكسين_ضبط_هتمل` | `emails.message.MessageTransformerMixin.set_html` | دالة |
| `يميلس_ميساج_ميساج_سيجن_ميكسين` | `emails.message.MessageSignMixin` | دالة |
| `يميلس_ميساج_ميساج_سيجن_ميكسين_دكيم` | `emails.message.MessageSignMixin.dkim` | دالة |
| `يميلس_ميساج_ميساج_سيجن_ميكسين_سيجن` | `emails.message.MessageSignMixin.sign` | دالة |
| `يميلس_ميساج_ميساج_سيجن_ميكسين_سيجن_بايتات` | `emails.message.MessageSignMixin.sign_bytes` | دالة |
| `يميلس_ميساج_ميساج_سيجن_ميكسين_سيجن_ميساج` | `emails.message.MessageSignMixin.sign_message` | دالة |
| `يميلس_ميساج_ميساج_سيجن_ميكسين_سيجن_نص` | `emails.message.MessageSignMixin.sign_string` | دالة |
| `يميلس_ميساج_ميساج_سيند_ميكسين` | `emails.message.MessageSendMixin` | دالة |
| `يميلس_ميساج_ميساج_سيند_ميكسين_سمتب_بول` | `emails.message.MessageSendMixin.smtp_pool` | دالة |
| `يميلس_ميساج_ميساج_سيند_ميكسين_سيند` | `emails.message.MessageSendMixin.send` | دالة |
| `يميلس_ميساج_ميساج_سيند_ميكسين_سيند_اسينك` | `emails.message.MessageSendMixin.send_async` | دالة |
| `يميلس_ميساج_هتمل` | `emails.message.html` | دالة |
| `يميلس_وتيلس_MIME_ميكسين` | `emails.utils.MIMEMixin` | دالة |
| `يميلس_وتيلس_MIME_ميكسين_اس_بايتات` | `emails.utils.MIMEMixin.as_bytes` | دالة |
| `يميلس_وتيلس_MIME_ميكسين_اس_نص` | `emails.utils.MIMEMixin.as_string` | دالة |
| `يميلس_وتيلس_افتراضي_ورل_فاليداتور` | `emails.utils.default_url_validator` | دالة |
| `يميلس_وتيلس_بارس_اسم_اند_يميل` | `emails.utils.parse_name_and_email` | دالة |
| `يميلس_وتيلس_بارس_اسم_اند_يميل_قائمة` | `emails.utils.parse_name_and_email_list` | دالة |
| `يميلس_وتيلس_حمّل_يميل_تشارسيتس` | `emails.utils.load_email_charsets` | دالة |
| `يميلس_وتيلس_ديكود_هيدير` | `emails.utils.decode_header` | دالة |
| `يميلس_وتيلس_رينديرابل` | `emails.utils.renderable` | دالة |
| `يميلس_وتيلس_ساف_MIME_مولتيبارت` | `emails.utils.SafeMIMEMultipart` | دالة |
| `يميلس_وتيلس_ساف_MIME_نص` | `emails.utils.SafeMIMEText` | دالة |
| `يميلس_وتيلس_سانيتيز_ادريس` | `emails.utils.sanitize_address` | دالة |
| `يميلس_وتيلس_سانيتيز_يميل` | `emails.utils.sanitize_email` | دالة |
| `يميلس_وتيلس_فورمات_تاريخ_هيدير` | `emails.utils.format_date_header` | دالة |
| `يميلس_وتيلس_فورماتادر` | `emails.utils.formataddr` | دالة |
| `يميلس_وتيلس_فيتش_ورل` | `emails.utils.fetch_url` | دالة |
| `يميلس_وتيلس_مخزّن_بروبيرتي` | `emails.utils.cached_property` | دالة |
| `يميلس_وتيلس_مخزّن_دنس_اسم` | `emails.utils.CachedDnsName` | دالة |
| `يميلس_وتيلس_مخزّن_دنس_اسم_جلب_فقدن` | `emails.utils.CachedDnsName.get_fqdn` | دالة |
| `يميلس_وتيلس_ميساج_ID` | `emails.utils.MessageID` | دالة |
| `يميلس_وتيلس_ينكود_هيدير` | `emails.utils.encode_header` | دالة |
| `يميلس_يكسك_HTTP_لودير_خطأ` | `emails.exc.HTTPLoaderError` | دالة |
| `يميلس_يكسك_باد_هيدير_خطأ` | `emails.exc.BadHeaderError` | دالة |
| `يميلس_يكسك_ونساف_URL_خطأ` | `emails.exc.UnsafeURLError` | دالة |
| `يميلس_يكسك_ينكومبليت_ميساج` | `emails.exc.IncompleteMessage` | دالة |
| `يميلس_USER_AGENT` | `emails.USER_AGENT` | ثابت |
| `يميلس_باكيند_سمتب_باكيند_SMTP_باكيند_افتراضي_سوكيت_مهلة` | `emails.backend.smtp.backend.SMTPBackend.DEFAULT_SOCKET_TIMEOUT` | ثابت |
| `يميلس_باكيند_سمتب_يو_باكيند_اسينك_SMTP_باكيند_افتراضي_سوكيت_مهلة` | `emails.backend.smtp.aio_backend.AsyncSMTPBackend.DEFAULT_SOCKET_TIMEOUT` | ثابت |
| `يميلس_باكيند_سمتب_يو_كلينت_TYPE_تشيكينج` | `emails.backend.smtp.aio_client.TYPE_CHECKING` | ثابت |
| `يميلس_ستور_ملف_ميميتيب_ونكنون` | `emails.store.file.MIMETYPE_UNKNOWN` | ثابت |
| `يميلس_ميساج_رفك5321_لينيسيب` | `emails.message.RFC5321_LINESEP` | ثابت |
| `يميلس_ميساج_ميساج_بويلد_ميكسين_ROOT_بريمبل` | `emails.message.MessageBuildMixin.ROOT_PREAMBLE` | ثابت |
| `يميلس_وتيلس_MAX_ريديريكتس` | `emails.utils.MAX_REDIRECTS` | ثابت |
| `يميلس_وتيلس_USER_AGENT` | `emails.utils.USER_AGENT` | ثابت |

# مكتبة libtmux للغة APL

مكتبة libtmux للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `libtmux`.

## التثبيت

```
عمار مكتبة تحميل libtmux
```

أو من داخل مشروعك:

```apl
استورد libtmux
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `libtmux`، فلازم تكون متسطبة:

```
pip install libtmux
```

## الكلمات اللي بتضيفها

**248 عنصراً عربياً** (الدوال: 236، الثوابت: 12).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `ليبتموكس_بان_بان` | `libtmux.pane.Pane` | دالة |
| `ليبتموكس_بان_بان_اربط` | `libtmux.pane.Pane.join` | دالة |
| `ليبتموكس_بان_بان_امسح` | `libtmux.pane.Pane.clear` | دالة |
| `ليبتموكس_بان_بان_امسح_هيستوري` | `libtmux.pane.Pane.clear_history` | دالة |
| `ليبتموكس_بان_بان_انسخ_نمط` | `libtmux.pane.Pane.copy_mode` | دالة |
| `ليبتموكس_بان_بان_باست_بوفير` | `libtmux.pane.Pane.paste_buffer` | دالة |
| `ليبتموكس_بان_بان_بريك_بان` | `libtmux.pane.Pane.break_pane` | دالة |
| `ليبتموكس_بان_بان_بيب` | `libtmux.pane.Pane.pipe` | دالة |
| `ليبتموكس_بان_بان_تشوس_بوفير` | `libtmux.pane.Pane.choose_buffer` | دالة |
| `ليبتموكس_بان_بان_تشوس_تري` | `libtmux.pane.Pane.choose_tree` | دالة |
| `ليبتموكس_بان_بان_تشوس_كلينت` | `libtmux.pane.Pane.choose_client` | دالة |
| `ليبتموكس_بان_بان_جد_نافذة` | `libtmux.pane.Pane.find_window` | دالة |
| `ليبتموكس_بان_بان_جديد_بان` | `libtmux.pane.Pane.new_pane` | دالة |
| `ليبتموكس_بان_بان_جلب` | `libtmux.pane.Pane.get` | دالة |
| `ليبتموكس_بان_بان_ديسبلي_بانيس` | `libtmux.pane.Pane.display_panes` | دالة |
| `ليبتموكس_بان_بان_ديسبلي_بوبوب` | `libtmux.pane.Pane.display_popup` | دالة |
| `ليبتموكس_بان_بان_ديسبلي_ميساج` | `libtmux.pane.Pane.display_message` | دالة |
| `ليبتموكس_بان_بان_ريسباون` | `libtmux.pane.Pane.respawn` | دالة |
| `ليبتموكس_بان_بان_ريسيت` | `libtmux.pane.Pane.reset` | دالة |
| `ليبتموكس_بان_بان_ريسيز` | `libtmux.pane.Pane.resize` | دالة |
| `ليبتموكس_بان_بان_ريسيز_بان` | `libtmux.pane.Pane.resize_pane` | دالة |
| `ليبتموكس_بان_بان_ريفريش` | `libtmux.pane.Pane.refresh` | دالة |
| `ليبتموكس_بان_بان_سواب` | `libtmux.pane.Pane.swap` | دالة |
| `ليبتموكس_بان_بان_سيليكت` | `libtmux.pane.Pane.select` | دالة |
| `ليبتموكس_بان_بان_سيليكت_بان` | `libtmux.pane.Pane.select_pane` | دالة |
| `ليبتموكس_بان_بان_سيند_بريفيكس` | `libtmux.pane.Pane.send_prefix` | دالة |
| `ليبتموكس_بان_بان_سيند_مفاتيح` | `libtmux.pane.Pane.send_keys` | دالة |
| `ليبتموكس_بان_بان_ضبط_تيتل` | `libtmux.pane.Pane.set_title` | دالة |
| `ليبتموكس_بان_بان_ضبط_هيغت` | `libtmux.pane.Pane.set_height` | دالة |
| `ليبتموكس_بان_بان_ضبط_ويدث` | `libtmux.pane.Pane.set_width` | دالة |
| `ليبتموكس_بان_بان_فروم_بان_يد` | `libtmux.pane.Pane.from_pane_id` | دالة |
| `ليبتموكس_بان_بان_فروم_ينف` | `libtmux.pane.Pane.from_env` | دالة |
| `ليبتموكس_بان_بان_قسّم` | `libtmux.pane.Pane.split` | دالة |
| `ليبتموكس_بان_بان_قسّم_نافذة` | `libtmux.pane.Pane.split_window` | دالة |
| `ليبتموكس_بان_بان_كابتور_بان` | `libtmux.pane.Pane.capture_pane` | دالة |
| `ليبتموكس_بان_بان_كلوك_نمط` | `libtmux.pane.Pane.clock_mode` | دالة |
| `ليبتموكس_بان_بان_كمد` | `libtmux.pane.Pane.cmd` | دالة |
| `ليبتموكس_بان_بان_كوستوميز_نمط` | `libtmux.pane.Pane.customize_mode` | دالة |
| `ليبتموكس_بان_بان_كيل` | `libtmux.pane.Pane.kill` | دالة |
| `ليبتموكس_بان_بان_موف` | `libtmux.pane.Pane.move` | دالة |
| `ليبتموكس_بان_بان_ينتير` | `libtmux.pane.Pane.enter` | دالة |
| `ليبتموكس_بيتيست_بلوجين_سيرفير_فاكتوري` | `libtmux.pytest_plugin.ServerFactory` | دالة |
| `ليبتموكس_خيارات_بارس_خيارات_إلى_قاموس` | `libtmux.options.parse_options_to_dict` | دالة |
| `ليبتموكس_خيارات_خيارات_ميكسين` | `libtmux.options.OptionsMixin` | دالة |
| `ليبتموكس_خيارات_خيارات_ميكسين_شو_خيار` | `libtmux.options.OptionsMixin.show_option` | دالة |
| `ليبتموكس_خيارات_خيارات_ميكسين_شو_خيارات` | `libtmux.options.OptionsMixin.show_options` | دالة |
| `ليبتموكس_خيارات_خيارات_ميكسين_ضبط_خيار` | `libtmux.options.OptionsMixin.set_option` | دالة |
| `ليبتموكس_خيارات_خيارات_ميكسين_ونسيت_خيار` | `libtmux.options.OptionsMixin.unset_option` | دالة |
| `ليبتموكس_خيارات_كونفيرت_قيم` | `libtmux.options.convert_values` | دالة |
| `ليبتموكس_خيارات_كونفيرت_قيمة` | `libtmux.options.convert_value` | دالة |
| `ليبتموكس_خيارات_هاندل_خيار_خطأ` | `libtmux.options.handle_option_error` | دالة |
| `ليبتموكس_خيارات_يكسبلود_اريس` | `libtmux.options.explode_arrays` | دالة |
| `ليبتموكس_خيارات_يكسبلود_كومبليكس` | `libtmux.options.explode_complex` | دالة |
| `ليبتموكس_سيرفير_سيرفير` | `libtmux.server.Server` | دالة |
| `ليبتموكس_سيرفير_سيرفير_اتاتش_سيسيون` | `libtmux.server.Server.attach_session` | دالة |
| `ليبتموكس_سيرفير_سيرفير_احذف_بوفير` | `libtmux.server.Server.delete_buffer` | دالة |
| `ليبتموكس_سيرفير_سيرفير_امسح_برومبت_هيستوري` | `libtmux.server.Server.clear_prompt_history` | دالة |
| `ليبتموكس_سيرفير_سيرفير_انتظار_فور` | `libtmux.server.Server.wait_for` | دالة |
| `ليبتموكس_سيرفير_سيرفير_بدء_سيرفير` | `libtmux.server.Server.start_server` | دالة |
| `ليبتموكس_سيرفير_سيرفير_بيند_مفتاح` | `libtmux.server.Server.bind_key` | دالة |
| `ليبتموكس_سيرفير_سيرفير_جد_وهير` | `libtmux.server.Server.find_where` | دالة |
| `ليبتموكس_سيرفير_سيرفير_جديد_سيسيون` | `libtmux.server.Server.new_session` | دالة |
| `ليبتموكس_سيرفير_سيرفير_جلب_حسب_يد` | `libtmux.server.Server.get_by_id` | دالة |
| `ليبتموكس_سيرفير_سيرفير_حمّل_بوفير` | `libtmux.server.Server.load_buffer` | دالة |
| `ليبتموكس_سيرفير_سيرفير_ديتاتش_كل_كلينتس` | `libtmux.server.Server.detach_all_clients` | دالة |
| `ليبتموكس_سيرفير_سيرفير_ديتاتش_كلينت` | `libtmux.server.Server.detach_client` | دالة |
| `ليبتموكس_سيرفير_سيرفير_ديسبلي_ميساج` | `libtmux.server.Server.display_message` | دالة |
| `ليبتموكس_سيرفير_سيرفير_ديسبلي_مينو` | `libtmux.server.Server.display_menu` | دالة |
| `ليبتموكس_سيرفير_سيرفير_ريس_يف_ديد` | `libtmux.server.Server.raise_if_dead` | دالة |
| `ليبتموكس_سيرفير_سيرفير_ريفريش_كلينت` | `libtmux.server.Server.refresh_client` | دالة |
| `ليبتموكس_سيرفير_سيرفير_ساف_بوفير` | `libtmux.server.Server.save_buffer` | دالة |
| `ليبتموكس_سيرفير_سيرفير_ساورك_ملف` | `libtmux.server.Server.source_file` | دالة |
| `ليبتموكس_سيرفير_سيرفير_سوسبيند_كلينت` | `libtmux.server.Server.suspend_client` | دالة |
| `ليبتموكس_سيرفير_سيرفير_سويتش_كلينت` | `libtmux.server.Server.switch_client` | دالة |
| `ليبتموكس_سيرفير_سيرفير_سيرتش_بانيس` | `libtmux.server.Server.search_panes` | دالة |
| `ليبتموكس_سيرفير_سيرفير_سيرتش_سيسيونس` | `libtmux.server.Server.search_sessions` | دالة |
| `ليبتموكس_سيرفير_سيرفير_سيرتش_نوافذ` | `libtmux.server.Server.search_windows` | دالة |
| `ليبتموكس_سيرفير_سيرفير_سيرفير_اكسيس` | `libtmux.server.Server.server_access` | دالة |
| `ليبتموكس_سيرفير_سيرفير_شغّل_شيل` | `libtmux.server.Server.run_shell` | دالة |
| `ليبتموكس_سيرفير_سيرفير_شو_برومبت_هيستوري` | `libtmux.server.Server.show_prompt_history` | دالة |
| `ليبتموكس_سيرفير_سيرفير_شو_بوفير` | `libtmux.server.Server.show_buffer` | دالة |
| `ليبتموكس_سيرفير_سيرفير_شو_ميساجيس` | `libtmux.server.Server.show_messages` | دالة |
| `ليبتموكس_سيرفير_سيرفير_ضبط_بوفير` | `libtmux.server.Server.set_buffer` | دالة |
| `ليبتموكس_سيرفير_سيرفير_فروم_ينف` | `libtmux.server.Server.from_env` | دالة |
| `ليبتموكس_سيرفير_سيرفير_قائمة_بوفيرس` | `libtmux.server.Server.list_buffers` | دالة |
| `ليبتموكس_سيرفير_سيرفير_قائمة_سيسيونس` | `libtmux.server.Server.list_sessions` | دالة |
| `ليبتموكس_سيرفير_سيرفير_قائمة_كلينتس` | `libtmux.server.Server.list_clients` | دالة |
| `ليبتموكس_سيرفير_سيرفير_قائمة_كوماندس` | `libtmux.server.Server.list_commands` | دالة |
| `ليبتموكس_سيرفير_سيرفير_قائمة_مفاتيح` | `libtmux.server.Server.list_keys` | دالة |
| `ليبتموكس_سيرفير_سيرفير_قفل_سيرفير` | `libtmux.server.Server.lock_server` | دالة |
| `ليبتموكس_سيرفير_سيرفير_قفل_كلينت` | `libtmux.server.Server.lock_client` | دالة |
| `ليبتموكس_سيرفير_سيرفير_كمد` | `libtmux.server.Server.cmd` | دالة |
| `ليبتموكس_سيرفير_سيرفير_كوماند_برومبت` | `libtmux.server.Server.command_prompt` | دالة |
| `ليبتموكس_سيرفير_سيرفير_كونفيرم_قبل` | `libtmux.server.Server.confirm_before` | دالة |
| `ليبتموكس_سيرفير_سيرفير_كيل` | `libtmux.server.Server.kill` | دالة |
| `ليبتموكس_سيرفير_سيرفير_كيل_سيرفير` | `libtmux.server.Server.kill_server` | دالة |
| `ليبتموكس_سيرفير_سيرفير_كيل_سيسيون` | `libtmux.server.Server.kill_session` | دالة |
| `ليبتموكس_سيرفير_سيرفير_هل_اليف` | `libtmux.server.Server.is_alive` | دالة |
| `ليبتموكس_سيرفير_سيرفير_ونبيند_مفتاح` | `libtmux.server.Server.unbind_key` | دالة |
| `ليبتموكس_سيرفير_سيرفير_وهير` | `libtmux.server.Server.where` | دالة |
| `ليبتموكس_سيرفير_سيرفير_يف_شيل` | `libtmux.server.Server.if_shell` | دالة |
| `ليبتموكس_سيرفير_سيرفير_يملك_سيسيون` | `libtmux.server.Server.has_session` | دالة |
| `ليبتموكس_سيسيون_سيسيون` | `libtmux.session.Session` | دالة |
| `ليبتموكس_سيسيون_سيسيون_آخر_نافذة` | `libtmux.session.Session.last_window` | دالة |
| `ليبتموكس_سيسيون_سيسيون_اتاتش` | `libtmux.session.Session.attach` | دالة |
| `ليبتموكس_سيسيون_سيسيون_اتاتش_سيسيون` | `libtmux.session.Session.attach_session` | دالة |
| `ليبتموكس_سيسيون_سيسيون_التالي_نافذة` | `libtmux.session.Session.next_window` | دالة |
| `ليبتموكس_سيسيون_سيسيون_بريفياوس_نافذة` | `libtmux.session.Session.previous_window` | دالة |
| `ليبتموكس_سيسيون_سيسيون_جد_وهير` | `libtmux.session.Session.find_where` | دالة |
| `ليبتموكس_سيسيون_سيسيون_جديد_نافذة` | `libtmux.session.Session.new_window` | دالة |
| `ليبتموكس_سيسيون_سيسيون_جلب` | `libtmux.session.Session.get` | دالة |
| `ليبتموكس_سيسيون_سيسيون_جلب_حسب_يد` | `libtmux.session.Session.get_by_id` | دالة |
| `ليبتموكس_سيسيون_سيسيون_ديتاتش_كلينت` | `libtmux.session.Session.detach_client` | دالة |
| `ليبتموكس_سيسيون_سيسيون_ريفريش` | `libtmux.session.Session.refresh` | دالة |
| `ليبتموكس_سيسيون_سيسيون_رينام_سيسيون` | `libtmux.session.Session.rename_session` | دالة |
| `ليبتموكس_سيسيون_سيسيون_سويتش_كلينت` | `libtmux.session.Session.switch_client` | دالة |
| `ليبتموكس_سيسيون_سيسيون_سيرتش_بانيس` | `libtmux.session.Session.search_panes` | دالة |
| `ليبتموكس_سيسيون_سيسيون_سيرتش_نوافذ` | `libtmux.session.Session.search_windows` | دالة |
| `ليبتموكس_سيسيون_سيسيون_سيليكت_نافذة` | `libtmux.session.Session.select_window` | دالة |
| `ليبتموكس_سيسيون_سيسيون_فروم_سيسيون_يد` | `libtmux.session.Session.from_session_id` | دالة |
| `ليبتموكس_سيسيون_سيسيون_فروم_ينف` | `libtmux.session.Session.from_env` | دالة |
| `ليبتموكس_سيسيون_سيسيون_قائمة_نوافذ` | `libtmux.session.Session.list_windows` | دالة |
| `ليبتموكس_سيسيون_سيسيون_قفل_سيسيون` | `libtmux.session.Session.lock_session` | دالة |
| `ليبتموكس_سيسيون_سيسيون_كمد` | `libtmux.session.Session.cmd` | دالة |
| `ليبتموكس_سيسيون_سيسيون_كيل` | `libtmux.session.Session.kill` | دالة |
| `ليبتموكس_سيسيون_سيسيون_كيل_سيسيون` | `libtmux.session.Session.kill_session` | دالة |
| `ليبتموكس_سيسيون_سيسيون_كيل_نافذة` | `libtmux.session.Session.kill_window` | دالة |
| `ليبتموكس_سيسيون_سيسيون_وهير` | `libtmux.session.Session.where` | دالة |
| `ليبتموكس_فورماتس_فورمات` | `libtmux.formats.Format` | دالة |
| `ليبتموكس_فورماتس_فورمات_اربط` | `libtmux.formats.Format.join` | دالة |
| `ليبتموكس_فورماتس_فورمات_يسكاب` | `libtmux.formats.Format.escape` | دالة |
| `ليبتموكس_كلينت_كلينت` | `libtmux.client.Client` | دالة |
| `ليبتموكس_كلينت_كلينت_ريفريش` | `libtmux.client.Client.refresh` | دالة |
| `ليبتموكس_كلينت_كلينت_ريكويست_كليبورد` | `libtmux.client.Client.request_clipboard` | دالة |
| `ليبتموكس_كلينت_كلينت_فروم_كلينت_اسم` | `libtmux.client.Client.from_client_name` | دالة |
| `ليبتموكس_كومون_تموكس_كمد` | `libtmux.common.tmux_cmd` | دالة |
| `ليبتموكس_كومون_جلب_ليبتموكس_فيرسيون` | `libtmux.common.get_libtmux_version` | دالة |
| `ليبتموكس_كومون_ريس_يف_ستدير` | `libtmux.common.raise_if_stderr` | دالة |
| `ليبتموكس_كومون_سيسيون_تشيك_اسم` | `libtmux.common.session_check_name` | دالة |
| `ليبتموكس_كومون_كمد_بروتوكول` | `libtmux.common.CmdProtocol` | دالة |
| `ليبتموكس_كومون_كمد_ميكسين` | `libtmux.common.CmdMixin` | دالة |
| `ليبتموكس_كومون_كمد_ميكسين_كمد` | `libtmux.common.CmdMixin.cmd` | دالة |
| `ليبتموكس_كومون_يسكاب_تريلينج_سيباراتور` | `libtmux.common.escape_trailing_separator` | دالة |
| `ليبتموكس_كومون_يملك_جت_فيرسيون` | `libtmux.common.has_gt_version` | دالة |
| `ليبتموكس_كومون_يملك_جت_فيرسيون_2` | `libtmux.common.has_gte_version` | دالة |
| `ليبتموكس_كومون_يملك_فيرسيون` | `libtmux.common.has_version` | دالة |
| `ليبتموكس_كومون_يملك_لت_فيرسيون` | `libtmux.common.has_lt_version` | دالة |
| `ليبتموكس_كومون_يملك_لت_فيرسيون_2` | `libtmux.common.has_lte_version` | دالة |
| `ليبتموكس_كومون_يملك_مينيموم_فيرسيون` | `libtmux.common.has_minimum_version` | دالة |
| `ليبتموكس_كومون_ينفيرونمينت_ميكسين` | `libtmux.common.EnvironmentMixin` | دالة |
| `ليبتموكس_كومون_ينفيرونمينت_ميكسين_احذف_ينفيرونمينت` | `libtmux.common.EnvironmentMixin.remove_environment` | دالة |
| `ليبتموكس_كومون_ينفيرونمينت_ميكسين_جيتينف` | `libtmux.common.EnvironmentMixin.getenv` | دالة |
| `ليبتموكس_كومون_ينفيرونمينت_ميكسين_شو_ينفيرونمينت` | `libtmux.common.EnvironmentMixin.show_environment` | دالة |
| `ليبتموكس_كومون_ينفيرونمينت_ميكسين_ضبط_ينفيرونمينت` | `libtmux.common.EnvironmentMixin.set_environment` | دالة |
| `ليبتموكس_كومون_ينفيرونمينت_ميكسين_ونسيت_ينفيرونمينت` | `libtmux.common.EnvironmentMixin.unset_environment` | دالة |
| `ليبتموكس_كونستانتس_بان_ديريكتيون` | `libtmux.constants.PaneDirection` | دالة |
| `ليبتموكس_كونستانتس_خيار_سكوب` | `libtmux.constants.OptionScope` | دالة |
| `ليبتموكس_كونستانتس_ريسيز_ادجوستمينت_ديريكتيون` | `libtmux.constants.ResizeAdjustmentDirection` | دالة |
| `ليبتموكس_كونستانتس_نافذة_ديريكتيون` | `libtmux.constants.WindowDirection` | دالة |
| `ليبتموكس_نافذة_نافذة` | `libtmux.window.Window` | دالة |
| `ليبتموكس_نافذة_نافذة_آخر_بان` | `libtmux.window.Window.last_pane` | دالة |
| `ليبتموكس_نافذة_نافذة_التالي_لياوت` | `libtmux.window.Window.next_layout` | دالة |
| `ليبتموكس_نافذة_نافذة_بريفياوس_لياوت` | `libtmux.window.Window.previous_layout` | دالة |
| `ليبتموكس_نافذة_نافذة_جد_وهير` | `libtmux.window.Window.find_where` | دالة |
| `ليبتموكس_نافذة_نافذة_جديد_بان` | `libtmux.window.Window.new_pane` | دالة |
| `ليبتموكس_نافذة_نافذة_جديد_نافذة` | `libtmux.window.Window.new_window` | دالة |
| `ليبتموكس_نافذة_نافذة_جلب` | `libtmux.window.Window.get` | دالة |
| `ليبتموكس_نافذة_نافذة_جلب_حسب_يد` | `libtmux.window.Window.get_by_id` | دالة |
| `ليبتموكس_نافذة_نافذة_دوّر` | `libtmux.window.Window.rotate` | دالة |
| `ليبتموكس_نافذة_نافذة_ديسبلي_ميساج` | `libtmux.window.Window.display_message` | دالة |
| `ليبتموكس_نافذة_نافذة_ريسباون` | `libtmux.window.Window.respawn` | دالة |
| `ليبتموكس_نافذة_نافذة_ريسيز` | `libtmux.window.Window.resize` | دالة |
| `ليبتموكس_نافذة_نافذة_ريفريش` | `libtmux.window.Window.refresh` | دالة |
| `ليبتموكس_نافذة_نافذة_رينام_نافذة` | `libtmux.window.Window.rename_window` | دالة |
| `ليبتموكس_نافذة_نافذة_سواب` | `libtmux.window.Window.swap` | دالة |
| `ليبتموكس_نافذة_نافذة_سيرتش_بانيس` | `libtmux.window.Window.search_panes` | دالة |
| `ليبتموكس_نافذة_نافذة_سيليكت` | `libtmux.window.Window.select` | دالة |
| `ليبتموكس_نافذة_نافذة_سيليكت_بان` | `libtmux.window.Window.select_pane` | دالة |
| `ليبتموكس_نافذة_نافذة_سيليكت_لياوت` | `libtmux.window.Window.select_layout` | دالة |
| `ليبتموكس_نافذة_نافذة_سيليكت_نافذة` | `libtmux.window.Window.select_window` | دالة |
| `ليبتموكس_نافذة_نافذة_شو_نافذة_خيار` | `libtmux.window.Window.show_window_option` | دالة |
| `ليبتموكس_نافذة_نافذة_شو_نافذة_خيارات` | `libtmux.window.Window.show_window_options` | دالة |
| `ليبتموكس_نافذة_نافذة_ضبط_نافذة_خيار` | `libtmux.window.Window.set_window_option` | دالة |
| `ليبتموكس_نافذة_نافذة_فروم_نافذة_يد` | `libtmux.window.Window.from_window_id` | دالة |
| `ليبتموكس_نافذة_نافذة_فروم_ينف` | `libtmux.window.Window.from_env` | دالة |
| `ليبتموكس_نافذة_نافذة_قائمة_بانيس` | `libtmux.window.Window.list_panes` | دالة |
| `ليبتموكس_نافذة_نافذة_قسّم` | `libtmux.window.Window.split` | دالة |
| `ليبتموكس_نافذة_نافذة_قسّم_نافذة` | `libtmux.window.Window.split_window` | دالة |
| `ليبتموكس_نافذة_نافذة_كمد` | `libtmux.window.Window.cmd` | دالة |
| `ليبتموكس_نافذة_نافذة_كيل` | `libtmux.window.Window.kill` | دالة |
| `ليبتموكس_نافذة_نافذة_كيل_نافذة` | `libtmux.window.Window.kill_window` | دالة |
| `ليبتموكس_نافذة_نافذة_لينك` | `libtmux.window.Window.link` | دالة |
| `ليبتموكس_نافذة_نافذة_موف_نافذة` | `libtmux.window.Window.move_window` | دالة |
| `ليبتموكس_نافذة_نافذة_ونلينك` | `libtmux.window.Window.unlink` | دالة |
| `ليبتموكس_نافذة_نافذة_وهير` | `libtmux.window.Window.where` | دالة |
| `ليبتموكس_نيو_بارس_اوتبوت` | `libtmux.neo.parse_output` | دالة |
| `ليبتموكس_نيو_فيتش_وبج` | `libtmux.neo.fetch_obj` | دالة |
| `ليبتموكس_نيو_فيتش_وبجس` | `libtmux.neo.fetch_objs` | دالة |
| `ليبتموكس_نيو_وبج` | `libtmux.neo.Obj` | دالة |
| `ليبتموكس_هوكس_هوكس_ميكسين` | `libtmux.hooks.HooksMixin` | دالة |
| `ليبتموكس_هوكس_هوكس_ميكسين_شغّل_هوك` | `libtmux.hooks.HooksMixin.run_hook` | دالة |
| `ليبتموكس_هوكس_هوكس_ميكسين_شو_هوك` | `libtmux.hooks.HooksMixin.show_hook` | دالة |
| `ليبتموكس_هوكس_هوكس_ميكسين_شو_هوكس` | `libtmux.hooks.HooksMixin.show_hooks` | دالة |
| `ليبتموكس_هوكس_هوكس_ميكسين_ضبط_هوك` | `libtmux.hooks.HooksMixin.set_hook` | دالة |
| `ليبتموكس_هوكس_هوكس_ميكسين_ضبط_هوكس` | `libtmux.hooks.HooksMixin.set_hooks` | دالة |
| `ليبتموكس_هوكس_هوكس_ميكسين_ونسيت_هوك` | `libtmux.hooks.HooksMixin.unset_hook` | دالة |
| `ليبتموكس_يكسك_ادجوستمينت_ديريكتيون_ريكويريس_ادجوستمينت` | `libtmux.exc.AdjustmentDirectionRequiresAdjustment` | دالة |
| `ليبتموكس_يكسك_امبيجواوس_خيار` | `libtmux.exc.AmbiguousOption` | دالة |
| `ليبتموكس_يكسك_انتظار_مهلة` | `libtmux.exc.WaitTimeout` | دالة |
| `ليبتموكس_يكسك_باد_سيسيون_اسم` | `libtmux.exc.BadSessionName` | دالة |
| `ليبتموكس_يكسك_بان_ادجوستمينت_ديريكتيون_ريكويريس_ادجوستمينت` | `libtmux.exc.PaneAdjustmentDirectionRequiresAdjustment` | دالة |
| `ليبتموكس_يكسك_بان_خطأ` | `libtmux.exc.PaneError` | دالة |
| `ليبتموكس_يكسك_بان_نوت_فاوند` | `libtmux.exc.PaneNotFound` | دالة |
| `ليبتموكس_يكسك_تموكس_ترانسبورت_خطأ` | `libtmux.exc.TmuxTransportError` | دالة |
| `ليبتموكس_يكسك_تموكس_سيسيون_يكسيستس` | `libtmux.exc.TmuxSessionExists` | دالة |
| `ليبتموكس_يكسك_تموكس_كوماند_مهلة` | `libtmux.exc.TmuxCommandTimeout` | دالة |
| `ليبتموكس_يكسك_تموكس_كوماند_نوت_فاوند` | `libtmux.exc.TmuxCommandNotFound` | دالة |
| `ليبتموكس_يكسك_تموكس_وبجيكت_دويس_نوت_يكسيست` | `libtmux.exc.TmuxObjectDoesNotExist` | دالة |
| `ليبتموكس_يكسك_خيار_خطأ` | `libtmux.exc.OptionError` | دالة |
| `ليبتموكس_يكسك_ديبريكاتيد_خطأ` | `libtmux.exc.DeprecatedError` | دالة |
| `ليبتموكس_يكسك_ريكويريس_ديجيت_ور_بيرسينتاج` | `libtmux.exc.RequiresDigitOrPercentage` | دالة |
| `ليبتموكس_يكسك_سوكيت_مسار_تو_لونج` | `libtmux.exc.SocketPathTooLong` | دالة |
| `ليبتموكس_يكسك_فاريابل_ونباكينج_خطأ` | `libtmux.exc.VariableUnpackingError` | دالة |
| `ليبتموكس_يكسك_فيرسيون_تو_لو` | `libtmux.exc.VersionTooLow` | دالة |
| `ليبتموكس_يكسك_ليب_تموكس_استثناء` | `libtmux.exc.LibTmuxException` | دالة |
| `ليبتموكس_يكسك_مولتيبل_اكتيف_نوافذ` | `libtmux.exc.MultipleActiveWindows` | دالة |
| `ليبتموكس_يكسك_مولتيبل_وبجيكتس_ريتورنيد` | `libtmux.exc.MultipleObjectsReturned` | دالة |
| `ليبتموكس_يكسك_نافذة_ادجوستمينت_ديريكتيون_ريكويريس_ادجوستمينت` | `libtmux.exc.WindowAdjustmentDirectionRequiresAdjustment` | دالة |
| `ليبتموكس_يكسك_نافذة_خطأ` | `libtmux.exc.WindowError` | دالة |
| `ليبتموكس_يكسك_نو_اكتيف_نافذة` | `libtmux.exc.NoActiveWindow` | دالة |
| `ليبتموكس_يكسك_نو_نوافذ_يكسيست` | `libtmux.exc.NoWindowsExist` | دالة |
| `ليبتموكس_يكسك_نوت_ينسيد_تموكس` | `libtmux.exc.NotInsideTmux` | دالة |
| `ليبتموكس_يكسك_وبجيكت_دويس_نوت_يكسيست` | `libtmux.exc.ObjectDoesNotExist` | دالة |
| `ليبتموكس_يكسك_ونكنون_خيار` | `libtmux.exc.UnknownOption` | دالة |
| `ليبتموكس_يكسك_ونكنون_كولور_خيار` | `libtmux.exc.UnknownColorOption` | دالة |
| `ليبتموكس_يكسك_ينفاليد_خيار` | `libtmux.exc.InvalidOption` | دالة |
| `ليبتموكس_بان_فورمات_سيباراتور` | `libtmux.pane.FORMAT_SEPARATOR` | ثابت |
| `ليبتموكس_بيتيست_بلوجين_TEST_سيسيون_بريفيكس` | `libtmux.pytest_plugin.TEST_SESSION_PREFIX` | ثابت |
| `ليبتموكس_بيتيست_بلوجين_USING_ZSH` | `libtmux.pytest_plugin.USING_ZSH` | ثابت |
| `ليبتموكس_سيرفير_LOG_اوتبوت_LINE_LIMIT` | `libtmux.server.LOG_OUTPUT_LINE_LIMIT` | ثابت |
| `ليبتموكس_سيرفير_TMUX` | `libtmux.server.TMUX` | ثابت |
| `ليبتموكس_سيرفير_TMUX_تمبدير` | `libtmux.server.TMUX_TMPDIR` | ثابت |
| `ليبتموكس_سيسيون_فورمات_سيباراتور` | `libtmux.session.FORMAT_SEPARATOR` | ثابت |
| `ليبتموكس_فورماتس_فورمات_سيباراتور` | `libtmux.formats.FORMAT_SEPARATOR` | ثابت |
| `ليبتموكس_كومون_LOG_اوتبوت_LINE_LIMIT` | `libtmux.common.LOG_OUTPUT_LINE_LIMIT` | ثابت |
| `ليبتموكس_كومون_TMUX_MAX_فيرسيون` | `libtmux.common.TMUX_MAX_VERSION` | ثابت |
| `ليبتموكس_كومون_TMUX_MIN_فيرسيون` | `libtmux.common.TMUX_MIN_VERSION` | ثابت |
| `ليبتموكس_نيو_فورمات_سيباراتور` | `libtmux.neo.FORMAT_SEPARATOR` | ثابت |

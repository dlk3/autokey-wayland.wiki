The following tables list all of the AutoKey script API methods.  The methods supported in the X11 and Wayland environments are indicated with green checks.

| Keyboard API | X11 | Wayland|
| -- | -- | -- |
| keyboard.fake_keypress() | ✔️ | ✔️ |
| keyboard.press_key() | ✔️ | ✔️ |
| keyboard.release_key() | ✔️ | ✔️ |
| keyboard.send_key() | ✔️ | ✔️ |
| keyboard.send_keys() | ✔️ | ✔️ |
| keyboard.wait_for_keyevent() | ✔️ | ✔️ |
| keyboard.wait_for_keypress() | ✔️ | ✔️ |

| Mouse API | X11 | Wayland |
| -- | -- | -- |
| mouse.click_absolute() | ✔️ | ✔️ |
| mouse.click_relative() | ✔️ | ✔️ |
| mouse.click_relative_self() | ✔️ | ✔️ |
| mouse.get_location() | ✔️ | ✔️ |
| mouse.get_relative_location() | ✔️ | ✔️ |
| mouse.move_cursor() | ✔️ | ✔️ |
| mouse.move_relative() | ✔️ | ✔️ |
| mouse.move_relative_self() | ✔️ | ✔️ |
| mouse.press_button() | ✔️ | ✔️ |
| mouse.release_button() | ✔️ | ✔️ |
| mouse.scroll_down() | ✔️ | ✔️ |
| mouse.scroll_up() | ✔️ | ✔️ |
| mouse.select_area() | ✔️ | ✔️ |
| mouse.wait_for_click() | ✔️ | ✔️ |

| Store API | X11 | Wayland |
| -- | -- | -- |
| store.get_global_value() | ✔️ | ✔️ |
| store.get_value() | ✔️ | ✔️ |
| store.has_key() | ✔️ | ✔️ |
| store.remove_global_value() | ✔️ | ✔️ |
| store.remove_value() | ✔️ | ✔️ |
| store.set_global_value() | ✔️ | ✔️ |
| store.set_value() | ✔️ | ✔️ |

| Dialog API | X11 | Wayland |
| -- | -- | -- |
| dialog.calendar() | ✔️ | ✔️ |
| dialog.choose_colour() | ✔️ | ✔️ |
| dialog.choose_directory() | ✔️ | ✔️ |
| dialog.combo_menu() | ✔️ | ✔️ |
| dialog.info_dialog() | ✔️ | ✔️ |
| dialog.input_dialog() | ✔️ | ✔️ |
| dialog.list_menu() | ✔️ | ✔️ |
| dialog.list_menu_multi() | ✔️ | ✔️ |
| dialog.open_file() | ✔️ | ✔️ |
| dialog.password_dialog() | ✔️ | ✔️ |
| dialog.save_file() | ✔️ | ✔️ |

| Clipboard API | X11 | Wayland |
| -- | -- | -- |
| clipboard.fill_clipboard() | ✔️ | ✔️¹ |
| clipboard.fill_selection() | ✔️ | ✔️¹ |
| clipboard.get_clipboard() | ✔️ | ✔️¹ |
| clipboard.get_selection() | ✔️ | ✔️¹ |
| clipboard.set_clipboard_image() | ✔️ | ✔️¹ |

¹ These methods only work in a script that is run from AutoKey's notification menu.  Wayland only allows applications that have a window open on the desktop with focus to interact with the clipboard.  Backgrounded application are not allowed access.

| System API | X11 | Wayland |
| -- | -- | -- |
| system.create_file() | ✔️ | ✔️ |
| system.exec_command() | ✔️ | ✔️ |

| Window API | X11 | Wayland |
| -- | -- | -- |
| window.activate() | ✔️ | ✔️2 |
| window.center_window() | ✔️ |  |
| window.close() | ✔️ | ✔️ |
| window.get_active_class() | ✔️ | ✔️ |
| window.get_active_geometry() | ✔️ |  |
| window.get_active_title() | ✔️ | ✔️ |
| window.move_to_desktop() | ✔️ |  |
| window.resize_move() | ✔️ |  |
| window.set_property() | ✔️ |  |
| window.switch_desktop() | ✔️ |  |
| window.wait_for_exist() | ✔️ |  |
| window.wait_for_focus() | ✔️ | ✔️ |

2 the ```switchDesktop``` and ```by_hex``` options are not supported

| Engine API | X11 | Wayland |
| -- | -- | -- |
| Engine.create_abbreviation() | ✔️ | ✔️ |
| Engine.create_folder() | ✔️ | ✔️ |
| Engine.create_hotkey() | ✔️ | ✔️ |
| Engine.create_phrase() | ✔️ | ✔️ |
| Engine.get_folder() | ✔️ | ✔️ |
| Engine.get_macro_arguments() | ✔️ | ✔️ |
| Engine.get_script_arguments() | ✔️ | ✔️ |
| Engine.get_script_keyword_arguments() | ✔️ | ✔️ |
| Engine.get_triggered_abbreviation() | ✔️ | ✔️ |
| Engine.remove_all_temporary() | ✔️ | ✔️ |
| Engine.run_script() | ✔️ | ✔️ |
| Engine.run_script_from_macro() | ✔️ | ✔️ |
| Engine.run_system_command_from_macro() | ✔️ | ✔️ |
| Engine.set_return_value() | ✔️ | ✔️ |

| HighLevel API | X11 | Wayland |
| -- | -- | -- |
| Highlevel.PatternNotFound | ✔️ | ✔️ |
| Highlevel.visgrep() | ✔️ | ✔️ |
| Highlevel.get_png_dim() | ✔️ | ✔️ |
| Highlevel.mouse_move() | ✔️ | ✔️ |
| Highlevel.mouse_rmove() | ✔️ | ✔️ |
| Highlevel.mouse_click() | ✔️ | ✔️ |
| Highlevel.mouse_pos() | ✔️ | ✔️ |
| Highlevel.click_on_pat() | ✔️ | ✔️ |
| Highlevel.move_to_pat() | ✔️ | ✔️ |
| Highlevel.acknowledge_gnome_notification() | ✔️ | ✔️ |

| Common API | X11 | Wayland |
| -- | -- | -- |
| ColourData | ✔️ | ✔️ |
| ColourData.from_html() | ✔️ | ✔️ |
| ColourData.from_zenity_tuple_str() | ✔️ | ✔️ |
| ColourData.hex_code | ✔️ | ✔️ |
| ColourData.html_code | ✔️ | ✔️ |
| ColourData.zenity_tuple_str | ✔️ | ✔️ |
| DialogData | ✔️ | ✔️ |
| DialogData.successful | ✔️ | ✔️ |
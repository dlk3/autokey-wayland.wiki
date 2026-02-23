| Keyboard API | X11 | Wayland|
| -- | -- | -- |
| Keyboard.fake_keypress() | ✔️ | ✔️ |
| Keyboard.press_key() | ✔️ | ✔️ |
| Keyboard.release_key() | ✔️ | ✔️ |
| Keyboard.send_key() | ✔️ | ✔️ |
| Keyboard.send_keys() | ✔️ | ✔️ |
| Keyboard.wait_for_keyevent() | ✔️ | ✔️ |
| Keyboard.wait_for_keypress() | ✔️ | ✔️ |

| Mouse API | X11 | Wayland |
| -- | -- | -- |
| Mouse.click_absolute() | ✔️ | ✔️ |
| Mouse.click_relative() | ✔️ | ✔️ |
| Mouse.click_relative_self() | ✔️ | ✔️ |
| Mouse.get_location() | ✔️ | ✔️ |
| Mouse.get_relative_location() | ✔️ | ✔️ |
| Mouse.move_cursor() | ✔️ | ✔️ |
| Mouse.move_relative() | ✔️ | ✔️ |
| Mouse.move_relative_self() | ✔️ | ✔️ |
| Mouse.press_button() | ✔️ | ✔️ |
| Mouse.release_button() | ✔️ | ✔️ |
| Mouse.scroll_down() | ✔️ | ✔️ |
| Mouse.scroll_up() | ✔️ | ✔️ |
| Mouse.select_area() | ✔️ | ✔️ |
| Mouse.wait_for_click() | ✔️ | ✔️ |

| Store API | X11 | Wayland |
| -- | -- | -- |
| Store.get_global_value() | ✔️ | ✔️ |
| Store.get_value() | ✔️ | ✔️ |
| Store.has_key() | ✔️ | ✔️ |
| Store.remove_global_value() | ✔️ | ✔️ |
| Store.remove_value() | ✔️ | ✔️ |
| Store.set_global_value() | ✔️ | ✔️ |
| Store.set_value() | ✔️ | ✔️ |

| QtDialog API | X11 | Wayland |
| -- | -- | -- |
| QtDialog.calendar() | ✔️ | ✔️ |
| QtDialog.choose_colour() | ✔️ | ✔️ |
| QtDialog.choose_directory() | ✔️ | ✔️ |
| QtDialog.combo_menu() | ✔️ | ✔️ |
| QtDialog.info_dialog() | ✔️ | ✔️ |
| QtDialog.input_dialog() | ✔️ | ✔️ |
| QtDialog.list_menu() | ✔️ | ✔️ |
| QtDialog.list_menu_multi() | ✔️ | ✔️ |
| QtDialog.open_file() | ✔️ | ✔️ |
| QtDialog.password_dialog() | ✔️ | ✔️ |
| QtDialog.save_file() | ✔️ | ✔️ |

| GtkDialog API | X11 | Wayland |
| -- | -- | -- |
| GtkDialog.calendar() | ✔️ | ✔️ |
| GtkDialog.choose_colour() | ✔️ | ✔️ |
| GtkDialog.choose_directory() | ✔️ | ✔️ |
| GtkDialog.info_dialog() | ✔️ | ✔️ |
| GtkDialog.input_dialog() | ✔️ | ✔️ |
| GtkDialog.list_menu() | ✔️ | ✔️ |
| GtkDialog.list_menu_multi() | ✔️ | ✔️ |
| GtkDialog.open_file() | ✔️ | ✔️ |
| GtkDialog.password_dialog() | ✔️ | ✔️ |
| GtkDialog.save_file() | ✔️ | ✔️ |

| QtClipboard API | X11 | Wayland |
| -- | -- | -- |
| QtClipboard.fill_clipboard() | ✔️ | ✔️ |
| QtClipboard.fill_selection() | ✔️ | ✔️ |
| QtClipboard.get_clipboard() | ✔️ | ✔️ |
| QtClipboard.get_selection() | ✔️ | ✔️ |
| QtClipboard.set_clipboard_image() | ✔️ | ✔️ |

| GtkClipboard API | X11 | Wayland |
| -- | -- | -- |
| GtkClipboard.fill_clipboard() | ✔️ | ✔️ |
| GtkClipboard.fill_selection() | ✔️ | ✔️ |
| GtkClipboard.get_clipboard() | ✔️ | ✔️ |
| GtkClipboard.get_selection() | ✔️ | ✔️ |
| GtkClipboard.selection | ✔️ | ✔️ |
| GtkClipboard.set_clipboard_image() | ✔️ | ✔️ |

| System API | X11 | Wayland |
| -- | -- | -- |
| System.create_file() | ✔️ | ✔️ |
| System.exec_command() | ✔️ | ✔️ |

| Window API | X11 | Wayland |
| -- | -- | -- |
| Window.activate() | ✔️ | ✔️ |
| Window.close() | ✔️ | ✔️ |
| Window.get_active_class() | ✔️ | ✔️ |
| Window.get_active_geometry() | ✔️ | ✔️ |
| Window.get_active_title() | ✔️ | ✔️ |
| Window.move_to_desktop() | ✔️ | ✔️ |
| Window.resize_move() | ✔️ | ✔️ |
| Window.set_property() | ✔️ | ✔️ |
| Window.switch_desktop() | ✔️ | ✔️ |
| Window.wait_for_exist() | ✔️ | ✔️ |
| Window.wait_for_focus() | ✔️ | ✔️ |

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
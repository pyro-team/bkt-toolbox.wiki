# Configuration file

This is an overview of the configuration possibilities in the `config.txt` file. If the key does not exist, you can simply create it on your own by adding a line `key = value`, e.g. `ppt_hide_format_tab = True`.

Key			| Values & Default		| Explanation
--- 			| --- 				| ---
async_startup 			| True, **False** 		| Asynchroner Start: Lädt die UI verzögert, wodurch der PowerPoint-Start beschleunigt wird. [BETA-Funktion]
log_level				| CRITICAL, ERROR, **WARNING**, INFO, DEBUG | Mindestlevel für Logging.
log_write_file			| True, **False**		| Log-Datei `bkt-debug.log` und `bkt-debug-py.log` schreiben an/aus
log_show_msgbox			| True, **False**			| Log-Einträge als Messagebox anzeigen.
show_exception			| **True**, False		| Kritische Fehler als Messagebox anzeigen.
local_fav_path			| *~*\Documents\BKT-Favoriten\		| Pfad zur Speicherung von BKT-Favoriten, bspw. Custom Formats, Farbleiste, Chartlib.
local_cache_path		| *{INSTALLDIR}*\resources\cache\		| Pfad zur Anlage von Cache-Dateien.
local_settings_path		| *{INSTALLDIR}*\resources\settings\	| Pfad zur Speicherung der Einstellungsdatenbank.
task_panes				| True, **False**	| Task Panes (Seitenleiste) de-/aktivieren. [BETA-Funktion]
use_keymouse_hooks		| **True**, False 	| Maus- und Tastaturevents verwenden, bspw. für Contextdialogs.
ppt_use_contextdialogs	| **True**, False 	| PowerPoint-Contextdialogs ein-/ausschalten.
ppt_hide_format_tab		| True, **False** 	| PowerPoint Format-Tab ein-/ausblenden, um den Wechsel zu dem Tab bei neuen Shapes zu verhindern.
ppt_activate_tab_on_new_shape   | True, **False**  | Ersten BKT-Tab aktivieren wenn ein neues Shape erstellt wird, um den Wechsel zum Format-Tab bei neuen Shapes zu verhindern. [BETA-Funktion]
excel_ignore_warnings	| True, **False** 	| Rückgängig-Warnmeldung in Excel nicht mehr anzeigen.

The following variables are used in the overview but cannot be used in the `config.txt` file:

<dl>
  <dt>~</dt>
  <dd>The user directory; typically C:\Users\USERNAME</dd>
  <dt>{INSTALLDIR}</dt>
  <dd>The BKT installation directory; typically ~\AppData\Local\BKT-Toolbox</dd>
</dl>

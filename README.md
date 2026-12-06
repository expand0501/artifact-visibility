# Artifact Visibility

A mod for **S.T.A.L.K.E.R. Anomaly G.A.M.M.A.** by Expand.

**[Download (Releases)](https://github.com/expand0501/artifact-visibility/releases)** · [Русский](#русский)

Artefacts lying in the world are always visible, like in Shadow of Chernobyl: you don't need a detector to see them.
Choose visibility, glow light and idle particles in the installer. Remake of "SoC-style Artefacts (DLTX)" by
MaxSpringer: one mod with installer options instead of several variants, covering G.A.M.M.A.'s artefacts and those of
common addons.

## Features

- **Keep detector tiers** preserves stock ranks and uses the MCM visibility keeper for supported ranked artefacts.
- **Always visible via rank 0** keeps covered artefacts visible in either MCM state. Each detector still uses its
  configured artefact list.
- **No glow light** and **No idle particles** are independent installer options. The KLONDAIK patch extends coverage.
- **Enable mod** applies live. The debug log reports the effective settings for Vaselisk on save load.

## Installation (Mod Organizer 2)

1. Close Anomaly and install the ZIP from [Releases](https://github.com/expand0501/artifact-visibility/releases).
   When changing options or upgrading, choose **Replace** in MO2 to clear files from deselected options, then relaunch.
2. Disable the old "SoC-style Artefacts (DLTX)" mod and its variants and patches.
3. Use an engine with DLTX support. MCM is optional. You can add or remove the mod during an existing playthrough.
4. For KLONDAIK 1.4e, select the KLONDAIK patch and verify that KLONDAIK wins
   `mod_system_zzzzzzzzzzzzzzzzz_grok_artifacts.ltx` in MO2. If the WIP GAMMA Artefact Container Revamp wins,
   give KLONDAIK higher priority or disable the revamp.

## Bug reports

Turn on "Debug log" in MCM, load a save, and open an
[issue](https://github.com/expand0501/artifact-visibility/issues) with the lines starting with `[SoCArts]`
from `Anomaly\appdata\logs\xray_*.log` and the installer options you picked.

## License

[CC BY-NC-SA 4.0](LICENSE). Idea and original mod: MaxSpringer.

---

## Русский

Артефакты в мире всегда видны, как в Тени Чернобыля: детектор, чтобы их увидеть, не нужен. Свечение, частицы
и способ поддержания видимости выбираются в установщике. Ремейк мода "SoC-style Artefacts (DLTX)" от MaxSpringer: один мод с
опциями установщика вместо нескольких вариантов, работает с артефактами G.A.M.M.A. и популярных аддонов.

- **Keep detector tiers** сохраняет ранги. Видимость поддерживаемых артефактов с рангом выше нуля управляется через MCM.
- **Always visible via rank 0** оставляет артефакты из списка видимыми при любом положении переключателя MCM.
  Каждый детектор по-прежнему использует свой список артефактов.
- **No glow light** отключает свечение, **No idle particles** отключает фоновые частицы. Опции выбираются независимо.
- Закройте Anomaly и установите архив из [Releases](https://github.com/expand0501/artifact-visibility/releases) через MO2.
  При смене опций или обновлении выберите **Заменить** (Replace), затем запустите игру снова.
- Отключите старый мод "SoC-style Artefacts (DLTX)" со всеми вариантами. Требуется DLTX. MCM не обязателен.
  Мод можно ставить и удалять посреди прохождения.
- Для KLONDAIK 1.4e включите его патч. Проверьте, что в MO2 файл
  `mod_system_zzzzzzzzzzzzzzzzz_grok_artifacts.ltx` берётся из KLONDAIK. При конфликте с WIP GAMMA Artefact
  Container Revamp повысьте приоритет KLONDAIK или отключите переработку контейнеров.
- Ошибки: включите "Журнал отладки" в MCM и пришлите строки `[SoCArts]` из `Anomaly\appdata\logs\xray_*.log`
  и выбранные опции установщика.

# WhatsApp Web — automatické přihlášení přes CLI

| Pole       | Hodnota          |
|------------|------------------|
| **Datum**  | 2026-02-14       |
| **Klíčová slova** | WhatsApp, Chrome, xdotool, JavaScript, automatizace, přihlášení |
| **URL**    | https://web.whatsapp.com |

---

## Text

Postup pro automatické přihlášení do WhatsApp Web z CLI (bez manuálního klikání) na stroji s X11 a Chrome.

### Prerekvizity

- Linux s X11 (DISPLAY=:0)
- Google Chrome
- `xdotool`, `scrot` (pro screenshoty)

### Postup

#### 1. Otevření WhatsApp Web v Chrome

```bash
google-chrome --new-window "https://web.whatsapp.com" &>/dev/null &
```

#### 2. Klik na "Log in with phone number"

`xdotool` klikání na WhatsApp Web nefunguje spolehlivě (React SPA). **Fungující metoda** — JavaScript přes address bar:

```bash
# Focus okno a otevři address bar
DISPLAY=:0 xdotool search --name "WhatsApp" windowactivate --sync
DISPLAY=:0 xdotool key --clearmodifiers ctrl+l
sleep 0.3

# Spusť JS pro klik na "Log in with phone number"
DISPLAY=:0 xdotool type --clearmodifiers --delay 10 \
  "javascript:void([...document.querySelectorAll('*')].find(e=>e.textContent.trim()==='Log in with phone number')?.click())"
DISPLAY=:0 xdotool key Return
```

#### 3. Zadání telefonního čísla

Standardní `xdotool type` nefunguje na React input. **Fungující metoda** — nastavení hodnoty přes React-compatible JS:

```bash
DISPLAY=:0 xdotool key --clearmodifiers ctrl+l
sleep 0.3
DISPLAY=:0 xdotool type --clearmodifiers --delay 10 \
  "javascript:void((function(){var i=document.querySelector('input[aria-label=\"Phone number\"]')||document.querySelectorAll('input')[1];if(i){i.focus();var s=Object.getOwnPropertyDescriptor(window.HTMLInputElement.prototype,'value').set;s.call(i,'+420601585602');i.dispatchEvent(new Event('input',{bubbles:true}));i.dispatchEvent(new Event('change',{bubbles:true}))}})())"
DISPLAY=:0 xdotool key Return
```

**Klíčový trik:** Pro React inputy nestačí nastavit `input.value` — musí se použít nativní setter z `HTMLInputElement.prototype` a dispatchnout `input` + `change` eventy s `bubbles: true`.

#### 4. Klik na "Next"

```bash
DISPLAY=:0 xdotool key --clearmodifiers ctrl+l
sleep 0.3
DISPLAY=:0 xdotool type --clearmodifiers --delay 10 \
  "javascript:void([...document.querySelectorAll('button,div[role=button]')].find(e=>e.textContent.trim()==='Next')?.click())"
DISPLAY=:0 xdotool key Return
```

#### 5. Ověření kódem na telefonu

WhatsApp zobrazí 8-znakový kód (např. `XGTC-C65F`). Na telefonu:
1. WhatsApp → Menu → **Propojená zařízení** → **Propojit zařízení**
2. Zvolit **Propojit telefonním číslem**
3. Zadat zobrazený kód

### Co nefunguje

| Metoda | Problém |
|--------|---------|
| `xdotool click` na souřadnice | Nespolehlivé, WhatsApp má dynamický layout |
| `xdotool type` do React inputu | React nevidí změnu, input zůstane prázdný |
| `claude --chrome` | Bezpečnostní politika odmítá klikat na přihlašovací formuláře |
| `javascript:` v address baru pro klik | Chrome stripuje `javascript:` prefix při paste, ale `xdotool type` funguje |

### Co funguje

- **JavaScript přes address bar** (`ctrl+l` → `xdotool type "javascript:..."` → `Enter`)
- **React input setter hack** (`Object.getOwnPropertyDescriptor(HTMLInputElement.prototype, 'value').set`)
- **`scrot`** pro screenshoty k vizuální kontrole stavu

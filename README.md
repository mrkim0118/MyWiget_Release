<p align="center">
  <img src="docs/icon.png" width="128" alt="MyWidget icon">
</p>

<h1 align="center">MyWidget</h1>

<p align="center">Desktop widgets for the weekly weather and stock / index charts, controlled from the tray</p>

<p align="center">Author: <b>Manggdy</b></p>

<p align="center"><b>English</b> | <a href="README.ko.md">한국어</a></p>

Two translucent cards sit on your desktop. The weather card shows the current weather and a 7-day forecast for where you are, and its color follows the sky (clear, cloudy, rain, snow, night). The market card shows line charts for KOSPI, KOSDAQ, NASDAQ and any stocks you add. Everything is set from the tray icon's right-click menu.

## Download

Get the latest installer from the [Releases](https://github.com/mrkim0118/MyWiget_Release/releases/latest) page:

- `MyWidget-Setup-<version>.exe`: installer (installs for the current user and adds Start menu and Desktop shortcuts)

## Features

- **Weekly weather**: current temperature, feels-like, humidity, wind, and a 7-day forecast with temperature range bars and rain chance.
- **Sky-colored card**: the weather card's background follows the current weather and time of day.
- **Location**: your current location by default (Windows location service, falling back to IP), or any region you search for.
- **Stock charts**: price, change from the previous close, and an area chart per symbol (red up, blue down); hover to see the value at a point.
- **Chart interval**: minute, day, week, month or year candles.
- **Market layout**: right-click the market widget > Symbol layout to stack symbols vertically, in one horizontal row, or in a grid.
- **Your own symbols**: search and add Korean or overseas stocks and indices, or remove any of them.
- **Exchange rates, gold, oil, coins**: add USD/JPY/EUR/CNY rates, international and Korean gold, WTI oil, and Upbit coins (Bitcoin, Ethereum and more) the same way as stocks; common ones are listed in the add window.
- **Large chart with trend lines**: double-click a symbol to open a big chart (up to 200 candles) that zooms with the mouse wheel and pans by dragging; draw trend lines by clicking two points. Lines extend to the latest candle and also show in the widget.
- **Resizable widgets**: drag any corner to scale a widget with its aspect ratio kept, or drag an edge to change only its width or height; the opposite side stays in place and each widget remembers its own size.
- **Target price alerts**: set a target per symbol; it is drawn as a dashed line inside the chart with the distance in %, and a popup appears once when the price reaches it.
- **D-day**: a separate widget counting down to dates you add, either a fixed date or every month on a given day (payday); the nearest comes first.
- **Quick memo**: a separate memo widget that saves as you type; like Sticky Notes, you write straight on the card.
- **Background colors**: right-click any widget > Background color to pick a preset or any color; text turns dark on light colors.
- **Calendar**: a monthly calendar widget with Korean public holidays (including Lunar New Year and Chuseok) in red and your D-days marked with a dot; ‹ › move between months.
- **Clipboard history**: remembers the last 20 texts you copied; press `Ctrl+Shift+Q` (or use the tray) to open the list and click one to copy it again. Kept in memory only, never written to disk.
- **Boss key**: press `Ctrl+Shift+H` anywhere to hide every widget and chart window at once; press it again to bring back exactly those windows.
- **Start with Windows**: registered as a startup program on first run; turn it off or on from the tray menu.
- **Tray menu**: show/hide each widget, always on top, transparency, refresh interval, reset positions, update check, quit.
- **Widget right-click menu**: right-click the weather card for region settings, or the market card for chart interval and symbols.
- **Update check**: on launch, checks the latest release and asks whether to download and install it.
- **Two separate widgets**: drag each one anywhere; positions are remembered.

## Requirements

- Windows 10/11 (WebView2, included in Windows 11)
- Windows location service turned on, for an accurate current location (optional)

## Usage

Run the installer, then start MyWidget from the Desktop or Start menu. The widgets appear at the top right of the screen.

### Controls

| Action | Result |
|---|---|
| Left-drag a widget | Move that widget (position is saved) |
| Hover a chart | Show the date and value at that point |
| Right-click the weather widget | Region, refresh, transparency, hide |
| Right-click the market widget | Chart interval, add/remove symbols, refresh, transparency, hide |
| Double-click a symbol | Open its large chart (zoom, pan, trend lines) |
| Right-click a symbol | Open its large chart, or set or clear its target price |
| Drag a corner | Scale the widget, aspect ratio kept (60–200%, saved) |
| Drag an edge | Change only the width or height (saved); right-click > Reset size undoes both |
| Right-click the tray icon | All settings, update check and Quit |

### Tray menu

| Item | Contents |
|---|---|
| Weather / market widget | Show or hide each widget |
| Weather region | Current location (auto) or Search region… |
| Chart interval | Minute / Day / Week / Month / Year |
| Symbols | Add symbol… (search) / Remove symbol |
| Always on top, Transparency, Refresh interval | Window options |
| D-day widget, Memo widget, Calendar widget | Show or hide each widget |
| Clipboard history | Open the list of recent copies (`Ctrl+Shift+Q`) |
| Hide all windows / Show hidden windows | Boss key, same as `Ctrl+Shift+H` |
| Start with Windows | Turn startup launch on or off |
| Refresh now, Reset positions, Check for updates, Quit | Actions |

### Target price

Right-click a symbol in the market widget and choose **Set target price…**. If the target is above the current price you are alerted when it rises to it; if below, when it falls to it. The alert pops up once; set the target again to re-arm it. Prices are checked at each refresh.

### Large chart

Wheel to zoom, drag to pan, **Fit all** to reset the view. Press **Draw trend line**, click a start point and an end point; a dashed preview follows the mouse and Esc cancels. Lines are saved per symbol and chart unit. **Remove last line** and **Remove all lines** act on the current unit.

## Data & Settings

| Data | Location |
|---|---|
| Settings (symbols, region, options, D-days, memo, trend lines) | `%APPDATA%\com.manggdy.mywidget\settings.json` |
| Widget positions | `%APPDATA%\com.manggdy.mywidget\.window-state.json` |

Delete the folder to reset everything.

## Limitations

- Stock data comes from Naver Finance's unofficial API, which may change without notice.
- Overseas symbols (e.g. NASDAQ) have no minute candles; their chart shows a "no data" note in minute mode.
- Minute candles show only the latest trading session (coins: the last 24 hours in 10-minute steps).
- Holidays come from [Nager.Date](https://date.nager.at); without internet the calendar shows weekends only.
- Clipboard history keeps text only (not images or files), and checks for new copies twice a second, so copies made faster than that keep only the last one. `Ctrl+Shift+V` was avoided because Chrome and Office use it for paste as plain text.
- The boss key is fixed to `Ctrl+Shift+H`. If another program already uses it, only the tray menu item works.
- Trend lines show in the widget only when both points fall within its last 60 candles. Korean and overseas stocks give at most 110 candles in the large chart.
- Gold and oil have no intraday data, so they show a "no data" note in minute mode. Their week and month charts are built from about one year of daily prices, and year charts from about five years.
- Without Windows location service, the current location comes from IP geolocation (ipwho.is) and can be off by tens of kilometers. Coordinates are sent to bigdatacloud.net to get the place name.


## Libraries

- [Tauri](https://tauri.app/) and [tauri-plugin-window-state](https://github.com/tauri-apps/plugins-workspace)
- [TradingView Lightweight Charts](https://www.tradingview.com/lightweight-charts/)
- [ureq](https://github.com/algesten/ureq)
- Data: [Open-Meteo](https://open-meteo.com/), Naver Finance, [Upbit](https://upbit.com/), [OpenStreetMap Nominatim](https://nominatim.org/), [BigDataCloud](https://www.bigdatacloud.com/), [ipwho.is](https://ipwho.is/)

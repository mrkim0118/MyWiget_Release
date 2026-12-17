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
- **Chart interval**: minute, day, week or month candles.
- **Your own symbols**: search and add Korean or overseas stocks and indices, or remove any of them.
- **Exchange rates, gold, oil, coins**: add USD/JPY/EUR/CNY rates, international and Korean gold, WTI oil, and Upbit coins (Bitcoin, Ethereum and more) the same way as stocks; common ones are listed in the add window.
- **Resizable widgets**: drag a widget's bottom-right corner to scale it with its aspect ratio kept; each widget remembers its own size.
- **Target price alerts**: set a target per symbol; it is drawn as a dashed line inside the chart with the distance in %, and a popup appears once when the price reaches it.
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
| Right-click a symbol | Set or clear its target price |
| Drag the bottom-right corner | Resize the widget (60–200%, saved); right-click > Reset size to undo |
| Right-click the tray icon | All settings, update check and Quit |

### Tray menu

| Item | Contents |
|---|---|
| Weather / market widget | Show or hide each widget |
| Weather region | Current location (auto) or Search region… |
| Chart interval | Minute / Day / Week / Month |
| Symbols | Add symbol… (search) / Remove symbol |
| Always on top, Transparency, Refresh interval | Window options |
| Start with Windows | Turn startup launch on or off |
| Refresh now, Reset positions, Check for updates, Quit | Actions |

### Target price

Right-click a symbol in the market widget and choose **Set target price…**. If the target is above the current price you are alerted when it rises to it; if below, when it falls to it. The alert pops up once; set the target again to re-arm it. Prices are checked at each refresh.

## Data & Settings

| Data | Location |
|---|---|
| Settings (symbols, region, options) | `%APPDATA%\com.manggdy.mywidget\settings.json` |
| Widget positions | `%APPDATA%\com.manggdy.mywidget\.window-state.json` |

Delete the folder to reset everything.

## Limitations

- Stock data comes from Naver Finance's unofficial API, which may change without notice.
- Overseas symbols (e.g. NASDAQ) have no minute candles; their chart shows a "no data" note in minute mode.
- Minute candles show only the latest trading session (coins: the last 24 hours in 10-minute steps).
- Gold and oil have no intraday data, so they show a "no data" note in minute mode. Their week and month charts are built from about one year of daily prices.
- Without Windows location service, the current location comes from IP geolocation (ipwho.is) and can be off by tens of kilometers. Coordinates are sent to bigdatacloud.net to get the place name.


## Libraries

- [Tauri](https://tauri.app/) and [tauri-plugin-window-state](https://github.com/tauri-apps/plugins-workspace)
- [TradingView Lightweight Charts](https://www.tradingview.com/lightweight-charts/)
- [ureq](https://github.com/algesten/ureq)
- Data: [Open-Meteo](https://open-meteo.com/), Naver Finance, [Upbit](https://upbit.com/), [OpenStreetMap Nominatim](https://nominatim.org/), [BigDataCloud](https://www.bigdatacloud.com/), [ipwho.is](https://ipwho.is/)

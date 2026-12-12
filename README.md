# Van Live Data

A free live-data dashboard for an OBD-II adapter, written with the Renault Trafic 2.0 dCi in mind (it works with most
OBD-II vehicles). It runs in your web browser – nothing to install.

**Open it:** https://andyschof.github.io/van-live-data/

## What you need
- An ELM327-type OBD adapter: USB (e.g. vLinker FS, OBDLink SX) or Bluetooth LE (e.g. vLinker MC+, OBDLink CX).
- Google Chrome or Microsoft Edge on a laptop, Chromebook or Android phone. iPhones and iPads can't connect to adapters.

## How to use it
1. Plug the adapter into the van's OBD socket and turn the ignition on.
2. Open the page and press **Connect USB** or **Connect Bluetooth**, then pick the adapter from the list.
   For Bluetooth there's no need to pair it in your phone's settings, but close the adapter's own app first.
3. Press **● Record** before a drive and **Save CSV** afterwards. **Replay CSV** plays a saved drive back through the gauges.
4. **Demo** shows a simulated van, so you can try it without an adapter.

## What it shows
Turbo boost, engine speed and load, temperatures, fuel rail pressure, battery voltage, EGR readings, fuel use and more,
depending on what your vehicle reports. It can also read (and, if you choose, clear) standard engine fault codes.

## Good to know
- It only reads standard OBD-II data. It doesn't change any settings in the vehicle (apart from the optional "Clear codes").
- Nothing is sent anywhere: the data stays in your browser until you save a CSV.
- Don't watch it while driving – record, and look afterwards.
- Not affiliated with Renault. Provided as-is, with no warranty; use at your own risk.

# Stadia X Windows Native

Use a Google Stadia controller as an Xbox 360 gamepad on Windows 10 or 11.
Stadia X reads the controller through Windows HID and forwards input and vibration
without WSL, BlueZ, or the Linux bridge.

**[Download the latest stable release](https://github.com/jkid92/Stadia-X-Windows-Native/releases/latest)** ·
[Pagina introduttiva](https://jkid92.github.io/Stadia-X-Windows-Native/) ·
[Setup and controls](README-WINDOWS-NATIVE.md)

## What it includes

- Up to four Stadia controllers with persistent player slots and custom mappings.
- A live test for physical inputs, bridge reports, and the final Windows XInput state.
- Per-controller battery monitoring and vibration, subject to controller firmware and Windows Bluetooth support.
- A self-contained Windows x64 installer. Driver installation may require administrator approval and a restart.

## Project Origins

Thanks to [offvault and the Stadia X contributors](https://github.com/offvault/Stadia-X).
Their original project made this one possible. The Windows Native line was developed in
[jkid92/Stadia-XYZ](https://github.com/jkid92/Stadia-XYZ) before moving here.
The [historical WSL release](https://github.com/jkid92/Stadia-XYZ/releases/tag/v0.5.41)
is still available in that repository as an archive.

## Components and License

- [.NET and Windows Forms](https://github.com/dotnet/winforms): Windows control center; [Windows HID](https://learn.microsoft.com/en-us/windows-hardware/drivers/hid/), [Bluetooth LE](https://learn.microsoft.com/en-us/windows/apps/develop/devices-sensors/bluetooth-low-energy-overview) and [XInput](https://learn.microsoft.com/en-us/windows/win32/xinput/xinput-game-controller-apis-portal) provide native device access and testing.
- [HidSharp 2.6.4](https://www.nuget.org/packages/HidSharp/2.6.4): direct controller HID access.
- [HidHide 1.5.230](https://github.com/nefarius/HidHide): prevents games from seeing duplicate input from the physical and virtual controllers.
- [VIIPER 0.10.1](https://github.com/Alia5/VIIPER) and [Viiper.Client 0.10.1](https://www.nuget.org/packages/Viiper.Client/0.10.1): local virtual gamepad server and its C# client.
- [usbip-win2 0.9.8.0](https://github.com/vadimgrn/usbip-win2): attaches the virtual Xbox 360 controllers to Windows.
- [SDL2 2.32.10](https://github.com/libsdl-org/SDL) and [SDL_GameControllerDB](https://github.com/gabomdq/SDL_GameControllerDB): independent reference for the Xbox output test. [Moonlight Qt](https://github.com/moonlight-stream/moonlight-qt) was a reference for the mapping workflow.
- [Inno Setup](https://jrsoftware.org/isinfo.php): Windows installer build tool.

Stadia X is distributed under the [MIT license](LICENSE.txt). See the
[asset and dependency credits](assets/ATTRIBUTION.md) and the bundled
`dependencies/THIRD-PARTY-NOTICES.txt` for component-specific terms.

## Build from Source

See [BUILD.md](BUILD.md) for the .NET 10 build, tests, and packaging workflow.

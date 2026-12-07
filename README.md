# shairport-sync-usbbp-arch

Minimalist Arch Linux `PKGBUILD` and prebuilt packages for **Shairport Sync** compiled strictly for **Classic AirPlay 1 (RAOP)** and direct **ALSA USB DAC** bit-perfect playback.

## Why this repository?

The official Arch Linux `shairport-sync` package enables AirPlay 2 (`nqptp`), PulseAudio, and PipeWire by default. For dedicated headless audio servers using an external USB DAC, Classic AirPlay 1 provides a simpler, rock-solid `16-bit / 44.1 kHz` lossless stream without extra clock daemons, multi-room resampling overhead, or ALSA device locking issues when switching between AirPlay and other players.

### Key differences from `extra/shairport-sync`:
- **Classic AirPlay 1 only:** Built without `--with-airplay-2` and `nqptp`.
- **Direct ALSA backend:** Stripped of PulseAudio, PipeWire, MQTT, and D-Bus overhead.
- **Modern FFmpeg ALAC decoder:** Uses `--with-ffmpeg` (recommended by upstream over the deprecated `hammerton` decoder).
- **Config protection:** Includes `backup=('etc/shairport-sync.conf')` so updates never overwrite your custom DAC settings.

## Installation

### Option 1: Prebuilt Package (Recommended)

Download the latest `.pkg.tar.zst` package from the [Releases](../../releases) page and install it:

```bash
sudo pacman -U shairport-sync-usbbp-git-*.pkg.tar.zst
```

### Option 2: Build from Source

```bash
git clone https://github.com/UncleZI/shairport-sync-usbbp-arch
cd shairport-sync-usbbp-arch
makepkg -si
```

## Bit-Perfect USB DAC Configuration

Edit `/etc/shairport-sync.conf` (replace `hw:XX` with your DAC's ALSA card name from `shairport-sync -h` and `aplay -l`):

```ini
general =
{
        name = "ARCH-MINI";
        service_type = "classic";
        interpolation = "vernier"; // Smooth, low-CPU clock drift compensation ("soxr" is also compiled in)
        output_backend = "alsa";
        playback_mode = "stereo";
        alac_decoder = "ffmpeg";
        ignore_volume_control = "yes";
};

sessioncontrol =
{
        allow_session_interruption = "yes";
        session_timeout = 60;
};

alsa =
{
        output_device = "hw:XX";
        output_rate = "auto";
        output_format = "auto";
        output_channels = "auto";
        period_size = 11025;
        buffer_size = 88200;
        use_mmap_if_available = "yes";
        disable_standby_mode = "never";
};
```

### Why these settings?
- `ignore_volume_control = "yes"`: Bypasses software attenuation for true `0 dB` bit-perfect output (control volume on your amplifier).
- `interpolation = "vernier"`: Uses Shairport Sync's lightweight packet-recoding interpolator to keep clocks aligned without audible clicks or heavy CPU load (you can switch to `"soxr"` or `"auto"` on faster CPUs).
- `disable_standby_mode = "never"` & `session_timeout = 60`: Releases the ALSA device 60 seconds after playback stops so other software can take over and USB Audio Device can enter standby.

## Usage

Enable and start the service:

```bash
sudo systemctl enable --now shairport-sync.service
```

## Credits

- [mikebrady/shairport-sync](https://github.com/mikebrady/shairport-sync) for the AirPlay audio player.

# Audio-Ducker-Pro for OBS Studio

Smart audio mixing - automatically lower music/game audio when microphone is active.

![Version](https://img.shields.io/badge/version-1.0.0-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![OBS](https://img.shields.io/badge/OBS-28.0%2B-orange)
![Python](https://img.shields.io/badge/python-3.8%2B-blue)

## Features

- **Auto Ducking**: Automatically reduce other audio when mic is active
- **Smart Detection**: Voice-activated ducking with adjustable threshold
- **Customizable Attack/Release**: Fine-tune how quickly audio fades
- **Visual Feedback**: Optional ducking indicator
- **Presets**: Gaming, IRL, Music, Podcast presets
- **Multi-language**: English, Spanish, Japanese, Chinese

## Installation

1. Download [`audio_ducker_pro.py`](audio_ducker_pro.py)
2. In OBS Studio, go to **Tools → Scripts**
3. Click the "+" button and select the downloaded file
4. Configure your audio sources in the script properties

## Configuration

### Audio Setup

1. Add your microphone as an audio source in OBS
2. Add the music/game audio sources you want to duck
3. Configure the script settings

### Settings

| Setting | Description | Default |
|---------|-------------|---------|
| Microphone Source | Which mic to monitor | - |
| Target Sources | Sources to duck | - |
| Threshold (dB) | Audio level to trigger ducking | -30 |
| Attack (ms) | How fast to reduce volume | 100 |
| Release (ms) | How fast to restore volume | 500 |
| Ducking (dB) | How much to reduce | 12 |
| Show Indicator | Display ducking status | Off |

### Presets

- **Gaming**: Quick ducking for voice chat
- **IRL Streaming**: Balanced for outdoor/content
- **Music Production**: Gentle ducking
- **Podcast**: Professional broadcast settings

## Requirements

- **OBS Studio**: 28.0 or higher
- **Python**: 3.8 or higher
- **Operating System**: Windows 10+, macOS 12+, Linux

## Troubleshooting

**Problem**: Audio not ducking
- **Solution**: Check mic levels and adjust threshold

**Problem**: Audio pumping
- **Solution**: Increase attack time, decrease release time

## Changelog

### Version 1.0.0 (2026-05-01)
- Initial release
- Voice-activated ducking
- Multiple presets
- Visual feedback

## Support

- Issues: [GitHub Issues](https://github.com/RakkoTV/Audio-Ducker-Pro/issues)
- Discussions: [GitHub Discussions](https://github.com/RakkoTV/Audio-Ducker-Pro/discussions)

## Donate

[![Donate](https://img.shields.io/badge/PayPal-Donate-blue)](https://www.paypal.com/cgi-bin/webscr?cmd=_donations&business=ramiro.silva.1993%40gmail%2ecom&lc=US&item_name=Support+Open+Source+Development&currency_code=USD)

## Connect With Me

- **[GitHub](https://github.com/RakkoTV)** - ⭐ 3 Stars
- **[LinkedIn](https://www.linkedin.com/in/ramiro-silva/)** - 👥 449 Contacts
- **[Instagram](https://www.instagram.com/Rakko.Tech)** - 👥 6,666 Followers
- **[Twitch](https://www.twitch.tv/RakkoTech)** - 👥 8,800 Followers
- **[X/Twitter](https://www.x.com/RakkoTech)** - 👥 245 Followers

## License

MIT License - see [LICENSE](LICENSE)

---

Made with ❤️ by [RakkoTV](https://github.com/RakkoTV)

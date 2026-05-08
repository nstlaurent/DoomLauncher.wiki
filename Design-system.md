# Design Principles
* **Opinionated, intuitive and safe for new users**
  * Don't use jargon like "iwads" "source port" etc without explanation
  * Sensible defaults ship out of the box
  * Don't expose user to choices that they aren't likely to understand or need
  * You have to know where to look to hit advanced or dangerous features
  * Few clicks required to achieve main workflows like playing a wad, resuming from latest save
* **Powerful, flexible and respectful for experienced users**
  * Respect their preferences
  * Assume they know what they are doing
  * Don't make them work
* **Feels like Doom**
  * Palette & themes that remind users of Doom - eg Tech Base for light mode, Hell for dark mode
  * Icons & buttons should remind users of Doom - eg blocky, like in-game switches, consistent style & colouring
  * Fonts need to be readable, but less readable Doomy fonts could be used for headings

# Tile view research
* Most similar apps have a full dedicated page rather than a sidebar
* Almost every app has a hover control to play in one click
* Every app has a hover effect to indicate that you can click on it, usually an enlargening animation, or colour or background change.
* Primary text, if not embedded in image, is always white, sans-serif and left aligned. 
* Secondary text is usually smaller, grey and left aligned
* Subtle grey outlines, drop shadows and rounded corners are popular ways to embellish the straight images

| App | Shape | Tile Background | Hover effect | Hover controls | Click action | Primary text | Secondary text | 
| -------- | -------- | -------- | -------- | -------- | -------- | -------- | -------- |
| Steam | Grey outline top | Drop shadow | Animated expand, gloss | None | Go to page | Title (part of image) | Hours played (centred) |
| Epic | Rounded corners | None | Bright wash | Favourite | Launch/Update/Install | Title (Bold, white, left) | Click action (Grey, left) |
| Bandcamp | Grey outline | None | Outline gets fainter, controls appear | Play button, scroll through images | View in side panel | Title, author (white, left) | Genre (grey) |
| Windows Media Player | Rounded corners, grey outline | None | Lightened background, controls appear | Select, Play, ...options | Go to page | Title (bold, white, left) | Author (grey, left) |
| Disney+ | Rounded corners | Drop shadow | Animated enlarge, heavy outline | None | Go to page | Title (part of image) | None | 
| Spotify | Rounded corners | None | Lightened background, controls appear | Play button | Go to page | Title (Bold, white, left) | Author (grey, left) |

# Basic / Advanced features analysis
## Tile context menu
| Feature | Basic/Advanced | Comment |
| ------- | -------------- | ------- |
| View text file | Advanced | |


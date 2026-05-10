# Introduction
Because we are designing for both casual and advanced users, we need to understand which features are catering to which groups, so we can make the basic functionality more obvious and accessible, and the sharp edges and pointy scissors a bit harder to reach.

Generally a feature is "advanced" if: 
* Special knowledge of Doom modding scene & jargon is required
* Includes low-level modification of database fields 
* Allows irreversible destructive updates
* Requires knowledge of, or fiddling with the file system or archive structure

# Conclusion
The context menus, Settings Form, Play Form, and File Panel are heavily laden with rarely used complexity. Rethinking the layout of these screens could provide a significantly simpler and more pleasant interface for most users most of the time, while retaining the flexibility and power when advanced users require it.

# Main screen
(1 / 6)
| Feature | 😈 Advanced? | Comment |
| ------- | ------------- | ------- |
| Basic search | | |
| Advanced search - select fields, Include All | 😈 | Users should rarely need this. |
| Tags sidebar | | |
| Play button | | |
| Downloads button | | |
| Update Available button | | |
| Game file count | | |

# Main context menu
(10 / 20)
| Feature | 😈 Advanced? | Comment |
| ------- | ------------- | ------- |
| Add files | | |
| Add directory | | Use case is that you already have your own WAD stash, this is very common |
| Add IWADs | 😈 | Official IWADs get auto-loaded from local Steam/Gog, and going off the rails with 3rd party IWads other than FreeDoom is pretty niche |
| Add files recursively | 😈 | Not clear how the motivation differs from the "Add directory", perhaps they can be one thing |
| Load WADs from Steam or Gog | | |
| Source Ports | | You need at least 1 source port, and many mods need something specific other than ZDoom. |
| Utilities | 😈 | Most users will never need a utility |
| Doom64 | 😈 | Most users will not be interested in Doom 64. (Maybe they should be!) |
| Create Zip from Directory | 😈 | What is this for? |
| Settings | | | 
| Manage Tags | | |
| Play | | | 
| Play Random | | Awesome |
| Sync status | 😈 | Low-level file/DB management thing. More app maturity over time = less need for stuff like this |
| Generate Text File | 😈 | Seems like a level-creator thing? Limited interest to most users |
| Cumulative statistics | | Awesome |
| Global cumulative statistics | 😈 | What's the difference? Probably shouldn't need to choose between the two |
| About | | | 
| Help | 😈 | Hear me out, we should try to get to a point where users do not require a document to read | 
| Manual update | 😈 | Most users would prefer automatic updates from the main panel, I assume |

# Play form
(9 / 14)
| Feature | 😈 Advanced? | Comment |
| ------- | ------------ | ------- |
| Profile | 😈 | Most users won't need profiles, and they're pretty subtle & complicated in practice |
| Port | | |
| IWAD | | Hopefully we sync the right one most of the time, and usually changing this is an error. But it's still unavoidably a core concept |
| Map/Skill | | |
| Play/Record demo | 😈 | Demos are kind of niche, users will rarely want to interact with this |
| Extra Params | 😈 | Niche |
| Save statistics | 😈 | Everyone loves stats, but why would the answer ever be no? |
| Load latest save | | Awesome |
| Screen filter | 😈 | Niche |
| Extra params only | 😈 | Niche |
| Additional files (Gameplay mods) |  | Playing around with gameplay mods like Brutal Doom is part of the fun of Doom modding |
| Additional files (generic use) | 😈 | Most wads run fine without extra files. It's for when you've got this one cranky mod that has a bunch of wad files and they have to be in order and you have to select DEH files, etc | 
| Select Individual files | 😈 |  |
| Remember settings | 😈 | Useful feature, but why would you ever say no? |


# Library views
## Grid view
(0 / 2)
| Feature | 😈 Advanced? | Comment |
| ------- | -------------- | ------- |
| Column sort | |  |
| Column resize | | |

## Tile view
(0 / 2)
| Feature | 😈 Advanced? | Comment |
| ------- | -------------- | ------- |
| Choose page size | |  |
| Page navigation | |  |

## Tile context menu
(8 / 16)
| Feature | 😈 Advanced? | Comment |
| ------- | -------------- | ------- |
| View text file | 😈| While some WADs contain essential information in the text, we already get most of it through the sync process |
| Open Archive | 😈| Looking inside archives shouldn't usually be necessary, we already sync most of the useful information |
| Play | |  |
| Edit | 😈| While occasionally unavoidable, this is rarely necessary, especially as syncing gets better |
| Resync | | This is a familiar concept to most users and is sometimes necessary |
| Resync (Ignore Titlepic) | 😈| Seems to be a fairly specific usecase? Not sure about the motivation |
| Update Metadata | 😈 | Users should almost never have to do this. It's a fairly dangerous feature that permanently alters the WAD file |
| Sort by | |  |
| Tag | | |
| Utility | 😈| Most users will never need utilities like SLADE |
| Delete | |  | 
| Rename | 😈 | This is occasionally necessary to separate two WADs that coincidentally have the same name, or two different versions of the same WAD. | 
| Generate Text File | 😈| Users should almost never need to do this. |
| Cumulative statistics | | Yay! Everyone loves stats. |
| Create shortcut | |  |
| Create Autoplay shortcut | |  |

# Sidebar
(0 / 2)
| Feature | 😈 Advanced? | Comment |
| ------- | -------------- | ------- |
| Title pic & screenshot carousel | | Awesome | 
| Stats | | Awesome | 
| Description | | |

# Files panel
(12 / 19)
| Feature | 😈 Advanced? | Comment |
| ------- | -------------- | ------- |
| Screenshots | | Awesome | 
| Demos | 😈 | This is cool but probably of limited interest to most |
| Saved games | | |
| Statistics | 😈| This level of detail is getting into expert territory | 
| Export screenshots | | Images are useful outside app |
| Export demos/saves | 😈 | Demos/saves rarely useful outside app | 
| Export all | 😈 | Not sure of the use case, backups maybe? | 
| Delete file | | |
| Add file | 😈 | Users should not generally need to introduce files from the outside |
| Open screenshot | | Full screen viewer, awesome |
| Open demos/saves | 😈| Demos/saves rarely useful outside app |
| Edit file | 😈 | Most users shouldn't need to worry about this | 
| Change file order | 😈 | Aesthetic choice for screenshots which affects which one gets picked for the thumbnail if there are no other thumbnail images. Bit obscure |
| Set First | 😈 | As above |
| Copy screenshot | | Images are useful outside app |
| Copy demos/saves | 😈 | Demos/saves rarely useful outside app |
| Copy All screenshots | | Images are useful outside app |
| Copy All demos/saves | 😈 | Demos/saves rarely useful outside app |
| Sort Images by Map | 😈 | Aesthetic choice. I think people who are really into their screenshot collection are advanced |

# Settings
## Configuration
(9 / 14)
| Feature | 😈 Advanced? | Comment |
| ------- | -------------- | ------- |
| Id Games URL | 😈 | Selecting a safe place to download random internet things from is an advanced use case | 
| Api Page | 😈 | Low-level and honestly dangerous to expose |
| Mirror Url | 😈 | Good option to have, but not important for most |
| Screenshot capture directories | 😈 | If you're into screenshots, why not. But generally this is managed |
| Game File Directory | 😈 | Useful for some. But generally this is managed |
| Screenshot preview size | | If you're into screenshots, why not.  |
| Show tab headers | | Tabs are unwieldy beyond a certain number of Tags, important setting |
| Copy Save files | 😈 | Not sure where we're at with save management, but DoomLauncher likes to be trusted to manage things. Most users would be happy with "Yes" |
| Allow multiple play sessions | 😈 | This is a very odd use case |
| Automatically pull titlpic | 😈 | Everyone loves title pics, is this a bandwidth-saving feature for users that like grid view? |
| Show Play Dialog | | Pretty reasonable thing for users to have an opinion on |
| Import screenshots | 😈 | Should be "yes" for almost everyone, DoomLauncher likes to manage things |
| Show tooltip | | Pretty reasonable thing for users to have an opinion on |
| Tile image size | | Pretty reasonable thing for users to have an opinion on |


## Launch Settings
(0 / 3)
| Feature | 😈 Advanced? | Comment |
| ------- | -------------- | ------- |
| Port | | | 
| IWad | | | 
| Skill | | | 

## File Management
(1 / 1)
| Feature | 😈 Advanced? | Comment |
| ------- | -------------- | ------- |
| File management dropdown | 😈 | Important decision, but anything other than "Managed" is for special people | 

## View
(0 / 3)
| Feature | 😈 Advanced? | Comment |
| ------- | -------------- | ------- |
| Theme |   | Awesome | 
| View type |   | Awesome | 
| Visible views | | |
 




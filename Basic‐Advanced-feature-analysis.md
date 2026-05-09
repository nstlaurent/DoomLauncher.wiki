Because we are designing for both casual and advanced users, we need to understand which features are catering to which groups, so we can make the basic functionality more obvious and accessible, and the sharp edges and pointy scissors a bit harder to reach.

Generally a feature is "advanced" if: 
* Special knowledge of Doom modding scene & jargon is required
* Includes low-level modification of database fields 
* Allows irreversible destructive updates
* Requires knowledge of, or fiddling with the file system or archive structure

# Main screen
| Feature | Basic/Advanced | Comment |
| ------- | -------------- | ------- |
| Basic search | Basic | |
| Advanced search - select fields, Include All | Advanced | Users should rarely need this. |
| Tags sidebar | Basic | |
| Play button | Basic | |
| Downloads button | Basic | |
| Update Available button | Basic | |
| Game file count | Basic | |

# Grid view
| Feature | Basic/Advanced | Comment |
| ------- | -------------- | ------- |
| Column sort | Basic |  |
| Column resize | Basic | |

# Tile view
| Feature | Basic/Advanced | Comment |
| ------- | -------------- | ------- |
| Choose page size | Basic |  |
| Page navigation | Basic |  |

# Tile context menu
| Feature | Basic/Advanced | Comment |
| ------- | -------------- | ------- |
| View text file | Advanced | While some WADs contain essential information in the text, we already get most of it through the sync process |
| Open Archive | Advanced | Looking inside archives shouldn't usually be necessary, we already sync most of the useful information |
| Play | Basic |  |
| Edit | Advanced | While occasionally unavoidable, this is rarely necessary, especially as syncing gets better |
| Resync | Basic | This is a familiar concept to most users and is sometimes necessary |
| Resync (Ignore Titlepic) | Advanced | Seems to be a fairly specific usecase? Not sure about the motivation |
| Update Metadata | Advanced | Users should almost never have to do this. It's a fairly dangerous feature that permanently alters the WAD file |
| Sort by | Basic |  |
| Tag | Basic | |
| Utility | Advanced | Most users will never need utilities like SLADE |
| Delete | Basic |  | 
| Rename | Advanced | This is occasionally necessary to separate two WADs that coincidentally have the same name, or two different versions of the same WAD. | 
| Generate Text File | Advanced | Users should almost never need to do this. |
| Cumulative statistics | Basic | Yay! Everyone loves stats. |
| Create shortcut | Basic |  |
| Create Autoplay shortcut | Basic |  |

# Sidebar
| Feature | Basic/Advanced | Comment |
| ------- | -------------- | ------- |
| Title pic & screenshot carousel | Basic | Awesome | 
| Stats | Basic | Awesome | 
| Description | Basic | |

# Files panel
| Feature | Basic/Advanced | Comment |
| ------- | -------------- | ------- |
| Screenshots | Basic | Awesome | 
| Demos | Advanced | This is cool but probably of limited interest to most |
| Saved games | Basic | |
| Statistics | Advanced | This level of detail is getting into expert territory | 
| Export screenshots | Basic | Image files are useful outside of the app |
| Export demos/saves | Advanced | Most users will not need these outside of the app | 
| Export all | Advanced | Not sure of the use case, backups maybe? | 
| Delete file | Basic | |
| Add file | Advanced | Users should not generally need to introduce files from the outside |
| Open image | Basic | Awesome |
| Open demos/saves | Advanced | Normally all you want to do with these is run them in-app |





 




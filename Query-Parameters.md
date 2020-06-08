Shogi Playground accepts the following query parameters.

- URL
  - `http://play.mogproject.com/index.html`
  - `https://play.mogproject.com/index.html`
- Method: `GET`

|Key|Value|Description|Example|
|:--|:--|:--|:--|
|`u`|*USEN Formatted String*|Game record (including branches) representation in the USEN (Url Safe sfen-Extended Notation) format.<br/><br/>Default: Hirate + No moves|`u=~0.7ku36e8uc.`|
|`sfen`|*SFEN Formatted String*|**\<DEPRECATED\>**<br/><br/>Game record representation (trunk only) in the SFEN (Shogi Forsyth-Edwards Notation) format.<br/><br/>Default: Hirate + No moves|`sfen=lnsgkgsnl/1r5b1/ppppppppp/9/9/9/PPPPPPPPP/1B5R1/LNSGKGSNL b - 0 7g7f 3c3d 2g2f`|
|`r`|*Encoded URL String*|URL to an external record file. The value must be encoded properly.|`r=https%3A%2F%2Fmogproject.com%2Fpath_to_the%2Fawesome.kif`|
|`move`|*x* or *y*`.`*x*|Display position.<br/><br/>*x*: Position Number<br/>*y*: Branch Number (Trunk=0)<br/><br/>Default: `0.0`|`move=5`<br/>`move=1.23`|
|`c`*x* or `c`*y*`.`*x*|String|Game comments.<br/><br/>*x*: Position Number<br/>*y*: Branch Number (Trunk=0)<br/><br/>Default: None|`c0=Comment%201`<br/>`c1.23=Comment%202`|
|`mlang`|`en` or `ja`|Message language.<br/><br/>`en`: English<br/>`ja`: Japanese<br/><br/>Default: Saved settings (if available) or the browser's default language|`mlang=en`|
|`rlang`|`en` or `ja`|Record language.<br/><br/>`en`: Western Notation<br/>`ja`: Japanese Notation<br/><br/>Default: Saved settings (if available) or the browser's default language|`rlang=ja`|
|`p`|Piece Graphic ID|Piece graphic.<br/><br/>See [the list](Licenses#piece-graphics) to know IDs.<br/><br/>Default: Saved settings (if available) or `ja1`|`p=en1`|
|`flip`|`true`, `false`, or `double`|Board flip.<br/><br/>`true`: Flipped<br/>`false`: Not Flipped<br/>`double`: Double Board Mode<br/><br/>Default: `false`|`flip=true`|
|`sz`|Positive Integer|Piece size. The width of a piece on board in pixels. This determines the board size.<br/><br/>Default: Saved settings (if available) or Automatic|`sz=30`|
|`layout`|`s`, `c`, or `w`|Board layout.<br/><br/>`s`: Standard<br/>`c`: Compact<br/>`w`: Wide<br/><br/>Default: Saved settings (if available) or Standard|`layout=w`|
|`colorbg`|Color|Board background color.|`colorbg=ffffff`|
|`colorcs`|Color|Cursor color.|`colorcs=e1b265`|
|`colorlm`|Color|Last move color.|`colorlm=e0e0e0`|
|`bi`|`en`, `ja`, or `n`|Coordinates on the board.<br/><br/>`en`: English<br/>`ja`: Japanese<br/>`n`: Numbers only<br/><br/>Default: Saved settings (if available) or the browser's default language|`bi=n`|
|`bn`|String|Black player's name.<br/><br/>Default: `Black` (depending on the message language)|`bn=Alice`|
|`wn`|String|White player's name.<br/><br/>Default: `White` (depending on the message language)|`wn=Bob`|
|`ve`|`true` or `false`|Visual effect.<br/><br/>`true`: Enabled<br/>`false`: Disabled<br/><br/>Default: Saved settings (if available) or `true`|`ve=false`|
|`se`|`true` or `false`|Sound effect.<br/><br/>`true`: Enabled<br/>`false`: Disabled<br/><br/>Default: Saved settings (if available) or `false`|`se=true`|
|`action`|`image` or `notes`|Special action.<br/><br/>`image`: Create image<br/>`notes`: Notes View Mode<br/><br/>Default: None|`action=image`|
|`free`|`true` or `false`|Free Mode. The turn-to-move never changes in the game play.<br/><br/>`true`: Enabled<br/>`false`: Disabled<br/><br/>Default: `false`|`free=true`|
|`embed`|`true` or `false`|Embedded Mode. The sidebars, menu, and Edit and Resign buttons are not shown.<br/><br/>`true`: Enabled<br/>`false`: Disabled<br/><br/>Default: `false`|`embed=true`|
|`wc`|`true` or `false`|**For Notes View**<br/> With comment only. Displays the positions with a comment only.<br/><br/>`true`: Enabled<br/>`false`: Disabled<br/><br/>Default: `false`|`wc=true`|
|`device`|`1` or `2`|**\<For Developers\>**<br/><br/>Specifies the device type.<br/><br/>`1`: Mobile Portrait<br/>`2`: Mobile Landscape<br/><br/>Default: Auto Detect|`device=1`|
|`dev`|`true` or `false`|**\<For Developers\>**<br/><br/>Dev Mode.<br/><br/>`true`: Use settings for the Dev environment<br/>`false`: Use settings for the production environment<br/><br/>Default: `false`|`dev=true`|
|`debug`|`true` or `false`|**\<For Developers\>**<br/><br/>Debug Mode.<br/><br/>`true`: Output verbose messages<br/>`false`: Not output debug messages<br/><br/>Default: `false`|`debug=true`|

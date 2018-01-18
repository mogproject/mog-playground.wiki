Shogi Playground accepts the following query parameters.

- URL
  - `http://play.mogproject.com/index.html`
  - `https://play.mogproject.com/index.html`
- Method: `GET`

|Key|Value|Description|Example|
|:--|:--|:--|:--|
|`u`|*USEN Formatted String*|Game record (including branches) representation in the USEN (Url Safe sfen-Extended Notation) format.<br/><br/>Default: Hirate + No moves|`u=~0.7ku36e8uc.`|
|`sfen`|*SFEN Formatted String*|**\<DEPRECATED\>**<br/><br/>Game record representation (trunk only) in the SFEN (Shogi Forsyth-Edwards Notation) format.<br/><br/>Default: Hirate + No moves|`sfen=lnsgkgsnl/1r5b1/ppppppppp/9/9/9/PPPPPPPPP/1B5R1/LNSGKGSNL b - 0 7g7f 3c3d 2g2f`|
|`mlang`|`en` or `ja`|Message language.<br/><br/>`en`: English<br/>`ja`: Japanese<br/><br/>Default: Saved settings (if available) or the browser's default language)|`mlang=en`|
|`rlang`|`en` or `ja`|Record language.<br/><br/>`en`: Western Notation<br/>`ja`: Japanese Notation<br/><br/>Default: Saved settings (if available) or the browser's default language)|`rlang=ja`|
|`p`|`ja1`, `ja2`, `ja3` or `en1`|Piece graphic.<br/><br/>`ja1`: Japanese One Character<br/>`ja2`: Japanese One Character Graphical<br/>`ja3`: Japanese Two Characters Graphical<br/>`en1`: Western One Character<br/><br/>Default: Saved settings (if available) or `ja1`|`p=en1`|
|`move`|*x* or *y*`.`*x*|Display position.<br/><br/>*x*: Position Number<br/>*y*: Branch Number (Trunk=0)<br/><br/>Default: `0.0`|`move=5`<br/>`move=1.23`|



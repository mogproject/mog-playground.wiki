Shogi Playground accepts the following query parameters.

- URL
  - `http://play.mogproject.com/index.html`
  - `https://play.mogproject.com/index.html`
- Method: `GET`

|Key|Value|Description|Example|
|:--|:--|:--|:--|
|`u`|*USEN Formatted String*|Game record (including branches) representation in the USEN (Url Safe sfen-Extended Notation) format.<br/><br/>Default: Hirate + No moves|`u=~0.7ku36e8uc.`|
|`sfen`|*SFEN Formatted String*|**This parameter is DEPRECATED.**<br/>Game record representation (trunk only) in the SFEN (Shogi Forsyth-Edwards Notation) format.<br/><br/>Default: Hirate + No moves|`sfen=lnsgkgsnl/1r5b1/ppppppppp/9/9/9/PPPPPPPPP/1B5R1/LNSGKGSNL b - 0 7g7f 3c3d 2g2f`|
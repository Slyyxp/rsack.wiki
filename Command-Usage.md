| Flag  | Description | Example |
| ------------- | ------------- | ------------- |
| `-v`, `--version`  | Outputs version | `rsack --version` |
| `-b`, `--bugs`  | Specifies you are downloading from Bugs.co.kr  | `rsack -b -u "https://music.bugs.co.kr/album/4071297"` |
| `-g`, `--genie`  | Specifies you are downloading from Genie.co.kr  | `rsack -g -u "https://genie.co.kr/detail/albumInfo?axnm=82537783"` |
| `-q`, `--qobuz` | Specifies you are downloading from Qobuz.com | `rsack -q -u "https://play.qobuz.com/album/zfpw0ohshs9kb"` |
| `-u`, `--url` | URL argument to be passed in conjunction with any of the above | `rsack -q -u "https://play.qobuz.com/album/zfpw0ohshs9kb"` |
| `-cfg`, `--config` | Deletes existing `rsack_settings.ini` and re-creates based on user-input | `rsack -cfg` |
```bash
#!/usr/bin/env bash

message() {
    echo "| iconName=dropboxstatus-$1"
    echo "---"
    echo "Open folder | href=file:///home/carlos/Dropbox iconName=folder"
    echo "Visit site | href=https://www.dropbox.com iconName=network"
    [[ $1 == "x" ]] && echo "Restart | bash='dropbox-cli start' " \
			    "iconName=player_start terminal=false"
}
case $(dropbox-cli status) in
    "Up to date") message "idle" ;;
    "Syncing"*)   message "busy"; message "busy2" ;;
    *)            message "x" ;;
esac
```

Save as `~/.config/argos/dropbox.6s.sh`.
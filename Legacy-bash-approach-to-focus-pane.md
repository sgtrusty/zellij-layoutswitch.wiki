Here is my previous bash approach with limited performance and responsivity:

```sh
#!/bin/bash

TARGET_PANE="$1"

if [ -z "$TARGET_PANE" ]; then
    echo "Usage: ./zellij-focus-pane.sh <pane_name>"
    exit 1
fi

MAX_RETRIES=15
COUNT=0

while [ $COUNT -lt $MAX_RETRIES ]; do
    CURRENT_FOCUS=$(zellij action dump-layout | grep 'pane.*name=' | grep 'focus=true' | sed -E 's/.*name="([^"]*)".*/\1/')

    if [ "$CURRENT_FOCUS" == "$TARGET_PANE" ]; then
        echo "Successfully focused pane: $TARGET_PANE"
        exit 0
    fi

    zellij action focus-next-pane
    ((COUNT++))
done

echo "Error: Pane '$TARGET_PANE' not found in the current tab."
exit 1
```

Keeping it here for posterity and documentation purposes.
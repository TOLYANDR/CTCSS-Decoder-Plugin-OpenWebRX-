The plugin must be located here:
/usr/lib/python3/dist-packages/htdocs/plugins/receiver/ctcss_decoder/

Inside it should contain the files:
ctcss_decoder.js
ctcss_decoder.css (optional; may remain empty because the panel styles are defined in ctcss_decoder.js)

Open the file:
/usr/lib/python3/dist-packages/htdocs/plugins/receiver/init.js

Add the line:
await Plugins.load("ctcss_decoder");

After that, restart the service with the command:
sudo systemctl restart openwebrx

Then refresh the OpenWebRX+ page with Ctrl+Shift+R to clear the browser cache and load the updated plugin files.

<img width="326" height="182" alt="image" src="https://github.com/user-attachments/assets/cd9771ef-c157-46d1-830e-7aaf36057e43" />


AUTO SQL: A small AUTO/MAN button that automatically fine-tunes the noise threshold.

LAST: Saves the last confirmed CTCSS code once a stable LOCK is achieved.

Q: Indicator for detection quality and confidence level.

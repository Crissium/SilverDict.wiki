# Running the server on iOS

Yes, SilverDict can run on iOS, though limited. Steps:

1. Install a-Shell from the App Store.
2. Download `SilverDict.zip` and extract it.
3. Install the requirements with pip.
4. Run `python server/server.py`.
5. If you need the web UI, run `python http_server/http_server.py`.
6. Keep the terminal running in the foreground.

Note that hunspell and opencc are not available on iOS.
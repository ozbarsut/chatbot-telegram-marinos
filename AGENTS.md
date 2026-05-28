## Cursor Cloud specific instructions

- This repository currently contains a WordPress plugin archive (`marinos-chatbot-tg-v40.zip`) rather than an unpacked application source tree or package-manager manifest.
- To run the product end to end, use a local WordPress install with PHP, MariaDB/MySQL, and the plugin installed from the zip; the plugin creates `wp_marinos_chatbot_logs` and `wp_marinos_tg_messages` on activation.
- When using `wp server` or PHP's built-in server, call the Telegram REST webhook with `?rest_route=/marinos-chatbot/v1/telegram`; pretty `/wp-json/...` routes can fall through to the homepage without rewrite support.
- Full Telegram delivery requires a real bot token, chat ID, and a public HTTPS webhook URL. For credential-free local smoke tests, a temporary MU plugin can mock WordPress HTTP requests to `https://api.telegram.org/`; do not commit that mock.
- There is no repo-native build step or test runner. Useful checks are PHP syntax checks over the installed plugin files, JavaScript syntax checks for `assets/chatbot.js`, plugin activation, and a chat -> webhook -> poll smoke test in WordPress.

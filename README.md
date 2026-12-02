# Airbox Node.js example

Send WhatsApp and Instagram messages with [Airbox](https://github.com/airboxhq) from Node.js: one REST API for both. The example sends on WhatsApp. To send on Instagram, set `channel` to `instagram` and `to` to the `from` of the customer's message.

## Run it

1. Get a test key: sign up at `<SIGNUP_URL>`. A test key sends to a simulator, so nothing reaches a real phone.
2. Put it in the environment:

   ```bash
   export AIRBOX_API_KEY=your-test-key
   ```

3. Install and run:

   ```bash
   npm install
   npm start
   ```

## License

MIT

# Goblin Type

[Play Goblin Type](https://goblintype.com/) — a free, no-account browser quiz for your friend group.

![Goblin Type homepage with an illustrated egg and a button to start the quiz](screenshots/home.png)

## How to hatch an egg

1. Answer twelve questions about yourself to find your self type and crack your egg.
2. Send the egg link to three friends. They each answer six questions about you and can leave you a private gift.
3. Return after the third contribution. **Certified** means their result matches your self type. **Plot Twist** means they hatched a different type.

Friends can play on their own schedules. For the cast of characters, see the [Goblin Dex](https://goblintype.com/types/).

## How it works

The quiz runs in the browser. Cloudflare Workers serves the game API and uses D1 to store the egg, contributions and hatch state. Canvas draws the story cards and can export a short video from supported browsers.

There is no account to create. A first name helps friends recognize your egg. Online features use an age check, and under-13 devices use a local-only flow. The game uses cookieless analytics and masks private identifiers from analytics URLs. See the [privacy notice](https://goblintype.com/privacy/) for details and deletion controls.

The [Plot Twist example](screenshots/plot-twist-demo.png) was rendered by the game's story card tool with demo data.

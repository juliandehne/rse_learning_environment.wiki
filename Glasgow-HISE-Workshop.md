# High Intensity Software Engineering Workshop

Feel free to work individually, in **pairs**, or in **groups**.

## Wanna Build A Client?

<img align="right" height="110" width="250" src="https://i.imgflip.com/b6sygf.jpg" alt="Do you want to build a snowman? | WANNA BUILD A CLIENT? | image tagged in do you want to build a snowman | made w/ Imgflip meme maker">

To play, you need an Internet-reachable web-app. If you already have one, or know how to spin one up, use or do that now and [skip to the next section](#shall-we-play-a-game).

Otherwise, follow the instructions below to use a **free** account on `fly.io` to host your app. 👇 

### FLY.IO Speedrun

* Sign up for a [**free** Fly.io plan](https://fly.io/changelog/introducing-the-free-plan/). (You'll need to enter a credit card, sorry. 🤷 )
* Install the [`flyctl`](https://docs.fly.io/flyctl/install) CLI app
* Clone and run one of the [Python demos](https://docs.fly.io/python/frameworks/)
  * [FastAPI](https://docs.fly.io/python/frameworks/flask)
  * [Flask](https://docs.fly.io/python/frameworks/fastapi)
  * [Streamlit](https://docs.fly.io/python/frameworks/streamlit)
  * No Matlab, sorry! 😁 

Your app should now be running. To update it, change the Python code as required and run **`fly deploy`**.

## Shall we play a game?

<img align="right" height="110" width="181" src="https://media.licdn.com/dms/image/v2/D4E22AQFAuqlbPiTwSA/feedshare-shrink_800/feedshare-shrink_800/0/1705248182436?e=2147483647&v=beta&t=1xv97UxHexedE7A_Le9DX6FEU_UPOkgK-1LQ2eK7OGc" alt="SHALL WE PLAY A GAME video still from War Games, 1983">

1. In your browser, visit [https://rse-extreme-server.fly.dev/](https://rse-extreme-server.fly.dev/). This is the main scoreboard of the game.
1. Click the **`I want to play!`** link in the top right.
1. In the form, enter **your name** and **your url**. (The URL should be your internet-reachable address of your application that you spun up, e.g. `https://fastapi-app-random-words-1234.fly.dev/`)
1. Once registered, you'll be redirected to your personal page. **Don't close the tab**!
1. Back in your **fly.io** (or equivalent!) page, go to your app view and select **Logs & Errors**
  * The log will display the requests you are receiving
  * The **game** is to quickly work out how to respond (correctly) to the requests and **redeploy** you app

## What about second game?

<img align="right" height="110" width="250" src="https://i.imgflip.com/b6u31q.jpg" alt="Hobbits discussing second breakfast">

1. If you fancy trying Robert's original version, add your client here: [https://og-extreme-startup.fly.dev/](https://og-extreme-startup.fly.dev/)
1. And repeat the joining steps from above ☝️ 
<details>

<summary>Sample FastAPI implementation</summary>

```python
from fastapi import FastAPI, Request
from fastapi.responses import PlainTextResponse

app = FastAPI()

def parseRequest(q: str | None) -> str:
    if q == "what is your name":
        return "Your Name"
    return "Hello, World!"

@app.get("/")
@app.post("/")
def index(request: Request):
    q = request.query_params.get("q")
    return PlainTextResponse(parseRequest(q))
```
</details>

<details>

<summary>Sample Flask implementation</summary>

```python
from flask import Flask, request

app = Flask(__name__)

def parseRequest(q: str | None) -> str:
    if q == "what is your name":
        return "Your Name"
    return "Hello, World!"

@app.route("/", methods=["GET", "POST"])
def index():
    q = request.args.get("q")
    return parseRequest(q)
```
</details>

<details>

<summary>Sample Streamlit implementation</summary>

```python
import streamlit as st

def parseRequest(q: str | None) -> str:
    if q == "what is your name":
        return "Your Name"
    return "Hello, World!"

q = st.query_params.get("q")
st.text(parseRequest(q))
```
</details>

Stick you hand up if you need help with anything. Feel empowered to help each other if you can!

## Free? In this economy?!?

<img align="right" height="110" width="208" src="https://cdn-v2.meme.com/memes/in-this-economy/in-this-economy-tina-belcher-in-this-economy.webp" alt="Tina Belcher 'In this economy?' meme">

Once the workshop is over, you can **delete** your app to make sure you don't incur any charges, or you can `fly scale count 0` to scale your app to zero machines to 🛑 stop it.

# Feedback

I'd love to hear your experience reports from participating in the workshop. Please [add comments to this issue](https://github.com/juliandehne/rse_learning_environment/issues/9) if you can!

# References

* Robert's [original implementation of Extreme Startup](https://github.com/rchatley/extreme_startup)
* Sample [starter-clients](https://github.com/sopra-steria-norge/extreme_startup_servers) in different languages (alas, still no Matlab!)
* [Regex101](https://regex101.com/) ([Now you have two problems.](https://softwareengineering.stackexchange.com/questions/223634/what-is-meant-by-now-you-have-two-problems))





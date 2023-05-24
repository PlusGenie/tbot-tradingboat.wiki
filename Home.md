## Convert TradingView PineScript Alerts into Interactive Brokers Orders
### Introduction
Although Interactive Brokers might not have built-in back-testing or forward-testing capabilities, these features can be incorporated using the strategy or indicator tools on TradingView.

TradingView can generate alert messages based on specific trading strategies, which are then sent to a trading bot. This bot subsequently transmits orders to Interactive Brokers, creating a dynamic and efficient trading ecosystem.

You can visualize the concept of the Trading Robot in the <span style="color:green">green</span> rectangle in the image that follows.

![image](https://github.com/PlusGenie/tbot-tradingboat/assets/1986788/63241d4a-fc9b-418a-8a79-4570372dfb80)


## What Trading Robot looks like:

TradingView dispatches alert messages using the HTTPS protocol. To receive these alert messages, the trading bot needs an HTTP server. Upon receiving the alert messages, the trading bot decodes them and places orders with Interactive Brokers accordingly.

In summary, the Trading Robot should comprise at least three parts:
1. HTTP server
1. Decoder for alert messages
1. Order Placement tools using TWS API or ib_insync API over IB Gateway or TWS workstation

Additional features including a reverse proxy, message brokers, and messaging applications can make the Trading Robot design more robust and modular.

We can visualize the platform as shown in the image below.

![image](https://github.com/PlusGenie/tbot-tradingboat/assets/1986788/6ffeae92-afcd-40bc-a43c-304cb8369420)

## Quick Installation for TBOT

The most straightforward way to test the TBOT application is by integrating it into the TradingBoat platform using Docker.

TradingBoat is a trading platform that receives orders from TradingView Webhook and places them into IB Gateway or TWS. The platform can use NGROK, Flask(TVWB), Redis, TBOT(ib_insync), and IB Gateway.

_**When you install the Docker TradingBoat, TBOT is automatically installed as well.**_

### How to Build Docker

To start, clone the repository:

`git clone https://github.com/PlusGenie/ib-gateway-docker`

Copy dotenv into the root directory:

`cd ib-gateway-docker`
`cp stable/tbot/dotenv .env`

Open the dotenv file using a text editor and update the values of:


  `TWS_USERID: The account name used to log in to TWS / IB Gateway`

 `TWS_PASSWORD: The password used to log in to TWS / IB Gateway`

 `VNC_SERVER_PASSWORD`

 `NGROK_AUTH: Authentication Token for NGROK as needed. (optional)`

Once these steps are complete, you can run Tbot on Tradingboat Docker using the following command:

`docker-compose up --build`

For a detailed installation guide for The docker TraingBoat, please refer to

[GitHub - PlusGenie/ib-gateway-docker: Interactive Brokers Gateway Docker](https://github.com/PlusGenie/ib-gateway-docker#readme)

## References
The complete source code repositories for the components inside TradingBoat are also available as follows:

* TBOT application: [GitHub - PlusGenie/tbot-tradingboat](https://github.com/PlusGenie/tbot-tradingboat.git) 
* Customized TVWB (Flask) for TradingBoat: [GitHub - PlusGenie/tradingview-webhooks-bot: Customized TradingView Webhooks Bot](https://github.com/PlusGenie/tradingview-webhooks-bot) 

* PineScript's TBOT library: [PineTradingbotWebhook — Library by AlphaCentauri66367](https://www.tradingview.com/script/xOO4qW1P-PineTradingbotWebhook/) 
* PineScript examples using the TBOT library: [GitHub - PlusGenie/tbot-pinescripts](https://github.com/PlusGenie/tbot-pinescripts) 


For a user-friendly video tutorial, I highly recommend referring to the comprehensive Udemy course available here: [Link to Udemy Course](https://www.udemy.com/course/simple-and-fast-trading-robot-setup-with-docker-tradingview?ref=tbot.plusgenie.com).
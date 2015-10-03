#####I. Operating model

![add](http://i757.photobucket.com/albums/xx212/ichirokudo/Ingame/fullsize_distr.jpg_zps85plq2sw.png)

         
#####II. Methods and face values to charge
1. <b>Phone card</b>: Is a payment method that allows users use Cards of vendors (Viettel, MobiFone, VinaPhone) or issuers (FPT, VNPTEpay) to pay for developers’ applications.

   <b>  List of face value (for all types of card):</b>
    - 10.000 VND<br/>
    - 20.000 VND<br/>
    - 30.000 VND<br/>
    - 50.000 VND<br/>
    - 100.000 VND<br/>
    - 200.000 VND<br/>
    - 300.000 VND<br/>
    - 500.000 VND<br/>
2. <b>Internet Banking</b>: Is a payment method that allows users use their Bank Account (registered Internet Banking service) to pay for developers’ applications.

    Face value to charge must be higher than  ```20.000 (VND)``` and lower than ```2.000.000 (VND)```.

3. <b>Google Play</b>: Is a payment method that allows users use their accounts on application store Google Play to pay for developers’ applications.

    This method is just used on applications published on Google Play.
    
    Face value complies with Google Play regulations.

4. <b>SMS</b>: Is a payment method that allows users send direct sms to phone carrier to pay for developers’ applications.

   <b>  List of face value (for all types of sms):</b>
    - 1.000 VND<br/>
    - 2.000 VND<br/>
    - 3.000 VND<br/>
    - 4.000 VND<br/>
    - 5.000 VND<br/>
    - 10.000 VND<br/>
    - 15.000 VND<br/>

#####III. Instant payment notification
1. <b>What is Instant Payment Notification - IPN ?</b>

    As soon as users finish transaction in system, Ingame will send Payment Notification to Developer’s system.
2. <b>How to select ```callback_url``` to send notification?</b>

    If Developer uses variable ```callback_url``` when calling function ```InGameSDK.getInstance().init()``` on InGameSDK, value of this variable will be used to be link for sending notification. Otherwise, Ingame will use the default path when registering on the website application Ingame.
	
3. <b> How notifications send?</b>

    In accordance with each payment method users use, Ingame will send different notifications to Developer’s system.
        
    In case Ingame System calls to Developer's system fails or received value 0 from Developer's system. The system will immediately re-send it 2 times for each next 100 seconds till successful until Ingame System received value 1.

3.1. <b>Card Payment Method</b>

a. <b> Protocol</b>: HTTP/GET<br/>
b. <b>Parameters</b></br>
- ```status```: Integer (Transaction status: 1 - successful, 0 - failed)
- ```app_id```: String (AppID issued by Ingame)
- ```transaction_id```: String (Transaction ID on Ingame system, Developer can use this ID to verify transaction)
- ```transaction_type```: CARD (Transaction type) 
- ```amount```: Float (Amount of transaction)
- ```currency```: String (Currency - VND, USD, ...)
- ```game_order```: String (Transaction code is created by Developer)
- ```country_code```: String (Country code - VN)
- ```response_time```:  String (Transaction time)
- ```user_id```: Integer (The ID of user)
- ```username```: String (The username of user)
- ```card_code```: String (Card's code)
- ```card_serial```: String (Card's serial)
- ```card_vendor```: String (Card provider: VIETTEL- Viettel mobile card, VINAPHONE – VinaPhone mobile card, MOBIFONE – MobiFone mobile card, FPT - FPT Gate Card, VNPTEPAY – MegaCard)
- ```hash```: String (Secured hash code to confirm IPN is called by Ingame system)

<b>Notes:</b>

```hash = md5(status + app_id + transaction_id + transaction_type + amount + currency + game_order + country_code + response_time + user_id + username + card_code + card_serial + card_vendor + app_secret);```

3.2. <b>Internet Banking Payment Method</b>

a. <b> Protocol</b>: HTTP/GET<br/>
b. <b>Parameters</b></br>
- ```status```: Integer (Transaction status: 1 - successful, 0 - failed)
- ```app_id```: String (AppID issued by Ingame)
- ```transaction_id```: String (Transaction ID on Ingame system, Developer can use this ID to verify transaction)
- ```transaction_type```: BANK (Transaction type) 
- ```amount```: Float (Amount of transaction)
- ```currency```: String (Currency - VND, USD, ...)
- ```game_order```: String (Transaction code is created by Developer)
- ```country_code```: String (Country code - VN)
- ```response_time```:  String (Transaction time)
- ```user_id```: Integer (The ID of user)
- ```username```: String (The username of user)
- ```bank_id```: String (The transaction id of bank)
- ```hash```: String (Secured hash code to confirm IPN is called by Ingame system)

<b>Notes:</b>

```hash = md5(status + app_id + transaction_id + transaction_type + amount + currency + game_order + country_code + response_time + user_id + username + bank_id + app_secret);```

3.3. <b>Google Play Payment Method</b>

a. <b> Protocol</b>: HTTP/GET<br/>
b. <b>Parameters</b></br>
- ```status```: Integer (Transaction status: 1 - successful, 0 - failed)
- ```app_id```: String (AppID issued by Ingame)
- ```transaction_id```: String (Transaction ID on Ingame system, Developer can use this ID to verify transaction)
- ```transaction_type```: GOOGLE (Transaction type) 
- ```amount```: Float (Amount of transaction)
- ```currency```: String (Currency - VND, USD, ...)
- ```game_order```: String (Transaction code is created by Developer)
- ```country_code```: String (Country code - VN)
- ```response_time```:  String (Transaction time)
- ```user_id```: Integer (The ID of user)
- ```username```: String (The username of user)
- ```google_id```: String (The google order id)
- ```hash```: String (Secured hash code to confirm IPN is called by Ingame system)

<b>Notes:</b>

```hash = md5(status + app_id + transaction_id + transaction_type + amount + currency + game_order + country_code + response_time + user_id + username + google_id + app_secret);```

3.4. <b>Apple Payment Method</b>

a. <b> Protocol</b>: HTTP/GET<br/>
b. <b>Parameters</b></br>
- ```status```: Integer (Transaction status: 1 - successful, 0 - failed)
- ```app_id```: String (AppID issued by Ingame)
- ```transaction_id```: String (Transaction ID on Ingame system, Developer can use this ID to verify transaction)
- ```transaction_type```: APPLE (Transaction type) 
- ```amount```: Float (Amount of transaction)
- ```currency```: String (Currency - VND, USD, ...)
- ```game_order```: String (Transaction code is created by Developer)
- ```country_code```: String (Country code - VN)
- ```response_time```:  String (Transaction time)
- ```user_id```: Integer (The ID of user)
- ```username```: String (The username of user)
- ```apple_id```: String (The apple transaction id )
- ```hash```: String (Secured hash code to confirm IPN is called by Ingame system)

<b>Notes:</b>

```hash = md5(status + app_id + transaction_id + transaction_type + amount + currency + game_order + country_code + response_time + user_id + username + apple_id + app_secret);```

3.5. <b>SMS Payment Method</b>

a. <b> Protocol</b>: HTTP/GET<br/>
b. <b>Parameters</b></br>
- ```status```: Integer (Transaction status: 1 - successful, 0 - failed)
- ```app_id```: String (AppID issued by Ingame)
- ```transaction_id```: String (Transaction ID on Ingame system, Developer can use this ID to verify transaction)
- ```transaction_type```: SMS (Transaction type) 
- ```amount```: Float (Amount of transaction)
- ```currency```: String (Currency - VND, USD, ...)
- ```game_order```: String (Transaction code is created by Developer)
- ```country_code```: String (Country code - VN)
- ```response_time```:  String (Transaction time)
- ```user_id```: Integer (The ID of user)
- ```username```: String (The username of user)
- ```sms_id```: String (The sms transaction id )
- ```hash```: String (Secured hash code to confirm IPN is called by Ingame system)

<b>Notes:</b>

```hash = md5(status + app_id + transaction_id + transaction_type + amount + currency + game_order + country_code + response_time + user_id + username + sms_id + app_secret);```


#####IV. Verify Transaction
1. <b>Why must verify transaction?</b>
 
 Transaction when Ingame calls to Developer’s system  ```(callback_url)``` in order to notify that it is partly protected based on calculating and comparing hash value.
      
In case that information about ```app_secret``` and ```(callback_url)``` of application is leaked (by translating wrong source code or by any reason), the fake transactions are possible.

2. <b>Describe API payment/confirm</b>
<br/>
<b>URL</b>: https://api.ingamemobi.com/sdk/confirm<br/>
<b>Data method</b>: HTTP/POST<br/>
<b>Parameters</b>:<br/>
```transaction_id```: String (The transaction code needs to be verified)<br/>
```app_id```: String<br/>
<b>Response data type</b>: JSON<br/>
    ```status```: Integer (Transaction state: 1 - successful, 0 - fails or not exists, 99 - The system can not query at this time.)<br/>
    ```data```: Object (Transaction info)<br/>
    ```data.transaction_id```: String (Transaction code)<br/>
    ```data.type```: String (Transaction type: CARD, BANK, GOOGLE_PLAY)<br/>
    ```data.amount```: Float (Amount of transaction)<br/>
    ```data.currency```: String (Currency - VND, USD, ...)<br/>
    ```data.game_order```: String (Transaction code is created by Developer)<br/>
    ```data.time```: String (Transaction time)<br/>
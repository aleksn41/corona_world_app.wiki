Since we are using 4 different APIs, there are bound to be data shortages, timeouts or temporary unavailable errors in plenty if the APIs are having problems.

Heads up! Especially the API used for the statistic (https://api.covid19api.com) usually blocks all incoming traffic (HTTP 503) if it deems that it cannot handle the requests. In our app this is remarked and returned as an error dialog, where the user may choose to retry the request:

<p align="center">
  <img src="https://user-images.githubusercontent.com/37518034/107239394-1b59b780-6a29-11eb-809e-a059d341d006.png" alt="Error Code 14:
     (API_CURRENTLY_NOT_AVAILABLE)
     Data service is currently unavailable.
     Please try again later."/>
</p>

If this happens please try waiting a while before repeating.
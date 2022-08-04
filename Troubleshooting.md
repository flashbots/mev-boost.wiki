# 502 errors in `registerValidator` request

Might look similar to this in the logs:

```
time="2022-08-04T07:57:50Z" level=warning msg="error calling registerValidator on relay" error="Post \"https://builder-relay-goerli-sf6.flashbots.net/eth/v1/builder/validators\": context deadline exceeded (Client.Timeout exceeded while awaiting headers)" method=registerValidator module=service numRegistrations=1000 ua=Go-http-client/1.1 url="https://builder-relay-goerli-sf6.flashbots.net/eth/v1/builder/validators"
```

* This means that the the request didn't finish in time until the mev-boost request timeout expires.
* Sending 1k validator registrations is about 500KB of data
* Slow connections from server to the relay might take more than 2 seconds to establish the connection and send the data

**Solution:**
- ensure your server has good connectivity (and bandwidth) to the US
- configure a smaller validatorRegistration bucket size on the beacon node (instead of sending up to 1k at once, try with 500)
- higher mev-boost request timeout - eg. 3.5s: `-request-timeout 3500`

# Other issues

Please create an issue for it here: https://github.com/flashbots/mev-boost/issues/new
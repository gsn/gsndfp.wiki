# intro
This is the documentation for gsndfp parameters.

* required - please send this value
* optional - we would love to have these values if it's not too much trouble

# required
- _**page**_: string for page or screen name
  - example: registration, coupon, circular
- _**evtname**_: string for action/event/behavior name 
  - example: add-to-list, select department
- _**dept**_: string identifying the department name
  - example: Beverages, Baby, etc... 
- _**storeid**_: string to identify the store 
- _**deviceid**_: string identify the device (kios, terminal, device, etc..), empty if website or unable to provide
- _**consumerid**_: the id you use to uniquely identify your consumer
- _**isanon**_: true/false determine if consumer is anonymous or registered with your site     
- _**loyaltyid**_: string identify consumer loyalty card id       

# optional
- _**aisle**_:            string
- _**category**_:         string
- _**shelf**_:            string
- _**brand**_:            string
- _**pcode**_:            string contain product code or upc
- _**pdesc**_:            string containing product description
- _**latlng**_: [0,0]     array of latitude, longitude if possible
- _**evtcategory**_:      string describe how you want to categorize this event/action.  ie. this action is part of (checkout process, circular, coupon, etc...)
- _**evtvalue**_:         number 
      
example: _**page**_ (order summary), _**evtcategory**_ (checkout), _**evtname**_ (transaction total), _**evtvalue**_ (100) for $100 
# additional parameters TBD

# demo
- http://gsn.github.io/gsndfp/demo/
- formatted source: https://github.com/gsn/gsndfp/blob/master/demo/index.html

# action trigger
initialize default action data with: **Gsn.Advertising.setDefault**

- just tag any dom element with class="gsnaction"
- provide action specific data-gsn-{parameter}="{value}"

Alternatively, manual refresh handling:
- Method 1 - make direct call to Gsn.Advertising.refresh(additionalActionParameterObject);

- Method 2 - call our action handler inside of your click event
```
$(someQuery).click(function(evt) {
  // do your event handling here
  Gsn.Advertising.actionHandler(evt);
  // return something here
});

// or if you don't need to handle it yourself
$(someQuery).click(Gsn.Advertising.actionHandler);
```

- Method 3 - use actionHandler directly
```
<div onclick="Gsn.Advertising.actionHandler" data-gsn-{parameter}="{value}"></div>
```

# Minimal script inclusion
Include jQuery 1.7.1 or higher, then include a single script tag with data-gsnid="idProvidedByGSN" attribute.  If you are testing then you can also include the GSN test URL by providing a data-api="http://clientapi.beta.gsn.io/api/v1" attribute.
```
<script src="../dist/gsndfp.js" data-gsnid="119"></script>
```

Use the method _**Gsn.Advertising.setDefault**_ to set global defaults.  That's it!

# Note
For legacy compatibility, where trigger is not available, you can use a timer to refresh adpods:
```
<script src="../dist/gsndfp.js" data-gsnid="119" data-timer="30"></script>
```
Timer value in # of seconds.
#Documentation for gsndfp parameters

* required - please send this value
* optional - we would love to have these values if it's not too much trouble

# required
- page: string for page or screen name
  - example: registration, coupon, circular
- evtname: string for action/event/behavior name 
  - example: add-to-list, select department
- dept: string identifying the department name
  - example: Beverages, Baby, etc... 
- storeid: string to identify the store 
- deviceid: string identify the device (kios, terminal, device, etc..), empty if website or unable to provide
- consumerid: the id you use to uniquely identify your consumer
- isanon: true/false determine if consumer is anonymous or registered with your site     
- loyaltyid: string identify consumer loyalty card id       

# optional
- aisle:            string
- category:         string
- shelf:            string
- brand:            string
- pcode:            string contain product code or upc
- pdesc:            string containing product description
- latlng: [0,0]     array of latitude, longitude if possible
- evtcategory:      string describe how you want to categorize this event/action.  ie. this action is part of (checkout process, circular, coupon, etc...)
- evtvalue:         number 
      
example: page (order summary), evtcategory (checkout), evtname (transaction total), evtvalue (100) for $100 
# additional parameters TBD
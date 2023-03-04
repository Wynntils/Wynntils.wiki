# Functions - Examples

### Current speed
```
My current speed is {bps} m/s
```

![image](https://user-images.githubusercontent.com/49001742/222897212-febd7d8c-0ad0-484e-9fdd-67115dc680c8.png)

### Current speed, no decimals
```
My current speed is {bps:0} m/s
```

![image](https://user-images.githubusercontent.com/49001742/222897219-2ccd2d5c-b437-496e-87e2-1c4243c11941.png)

### Current XP Progress, raw numbers:
```
&a({xp_raw:0}/{xp_req_raw:0}) &6{xp_pct:2}%
```

![image](https://user-images.githubusercontent.com/49001742/222896731-20dd3737-2471-48f6-baa5-5558981ef039.png)


### Current XP progress, simplified:
```
&a({xp}/{xp_req}) &6{xp_pct:2}%
```

![image](https://user-images.githubusercontent.com/49001742/222896740-7ed162f8-20ea-4556-975d-a391bc898912.png)

### Inventory Slots / Inventory Full
```
{if_str(eq(inv_free;0); "&cInventory full!"; concat(concat("&2"; string(inv_free)); " free slot"))}
```
![image](https://user-images.githubusercontent.com/49001742/222897077-148c0d24-8155-4723-ad3c-b3c09946c4d2.png)
![image](https://user-images.githubusercontent.com/49001742/222897102-b02ec8f8-d2df-4aab-bd23-b716494f8517.png)

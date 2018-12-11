## **SPIN:**

Spin the slot machine and find the winnings.

### Request
```
POST /api/machines/:machine/spins
```
```
:machine - 'atkins-diet'
```

##### JWT 
```
{
  "uid": "<userid>",
  "chips": 100,
  "bet": 5
}
```

### Example 
```
curl "http://localhost:7070/api/machines/atkins-diet/spins" -d 'JWT Token'
```
        

### Response

On Success: 200

```
{
    "total": 200, // total win
    "spins": [ 
        {
            "type": "main", // can be main or free spins
            "total": 200,     // winning in spin
            "stops": [      // real stops
                13,
                18,
                9
            ]
            "lines": [{
 		"index": 1, - number of the line
  		"symbol": 3, - paid symbol, can be code or index
  		"count": 3, - number of symbols paid
  		"payout": 200 - payout
		},
            ]
        }
    ],
    "jwt": "<{ // JWT String
	       uid: “userid”,
	       chips: 0,
	       bet: 5
             }>"
}
```

On Failure: 

```
{
    "err": "error msg"
}
```

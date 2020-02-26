```javascript
{
  entities: {
    sneaker: {
      1: {
        id: 1,
        name: "Yeezy Boost 350 V2 Earth",
        ticker: "YB350V2-RTH",
        style: "FX9033",
        colorway: "EARTH/EARTH/EARTH",
        retail_price: 220,
        release_date: 02/22/2020,
        brand: "adidas"
        description: ""
      },
      2: {
        id: 2,
        name: "Jordan 11 Retro Playoffs Bred (2019)",
        ticker: "AJ11-PO19",
        style: "378037-061",
        colorway: "BLACK/WHITE-VARSITY RED",
        retail_price: 220,
        release_date: 12/14/2019,
        brand: "nike"
        description: "Jordan Brand brings back a monument of Jordan hype with the Air Jordan 11 Retro Playoffs Bred, now available on StockX. These sneakers represent MJ’s comeback from retirement to win his fourth title with the Chicago Bulls and the 1996 Finals MVP. This is the fourth time this colorway has been retroed since it’s original debut."
      },
      3: {
        id: 3,
        name: "SB Dunk Low Raygun Tie-Dye Black",
        ticker: "SBDNKL-RGTD",
        style: "BQ6832-001",
        colorway: "BLACK/BLACK-ORANGE FLASH",
        retail_price: 100,
        release_date: 12/28/2019,
        brand: "nike"
        description: ""
      }
    },
    users: {
      11: {
        id: 11,
        username: "Jordan James",
        emails: "jordanjames123@gmail.com",
        password_digest: "kfasdlj23412jksdjfa",
        session_token: "itkkdi1992"        
      }
    },
    Item_listing: {
      1: {
      	id: 1,
        sneaker_id: 1,
        price: 300,
        size: 7.5
      },
      8: {
        id: 8,
        sneaker_id: 2,
        price: 290,
        size: 9.5
      },
      10: {
        id: 10,
        sneaker_id: 3,
        price: 500,
        size: 6.5
      }
    },
    Shopping_Cart: {
      1: {
        id: 1,
        sneaker_id: 2,
        user_id: 11        
      }
    },
    Follower: {
      1: {
        id: 1,
        sneaker_id: 2,
        follower_id: 11        
      }
    }
  }
}
```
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
        retailPrice: 220,
        releaseDate: 02/22/2020,
        brand: "adidas"
        description: ""
      },
      2: {
        id: 2,
        name: "Jordan 11 Retro Playoffs Bred (2019)",
        ticker: "AJ11-PO19",
        style: "378037-061",
        colorway: "BLACK/WHITE-VARSITY RED",
        retailPrice: 220,
        releaseDate: 12/14/2019,
        brand: "nike"
        description: "Jordan Brand brings back a monument of Jordan hype with the Air Jordan 11 Retro Playoffs Bred, now available on StockX. These sneakers represent MJ’s comeback from retirement to win his fourth title with the Chicago Bulls and the 1996 Finals MVP. This is the fourth time this colorway has been retroed since it’s original debut."
      },
      3: {
        id: 3,
        name: "SB Dunk Low Raygun Tie-Dye Black",
        ticker: "SBDNKL-RGTD",
        style: "BQ6832-001",
        colorway: "BLACK/BLACK-ORANGE FLASH",
        retailPrice: 100,
        releaseDate: 12/28/2019,
        brand: "nike"
        description: ""
      }
    },
    users: {
      11: {
        id: 11,
        username: "Jordan James",
        emails: "jordanjames123@gmail.com",
        passwordDigest: "kfasdlj23412jksdjfa",
        sessionSoken: "itkkdi1992"        
      }
    },
    itemListing: {
      1: {
      	id: 1,
        sneakerId: 1,
        price: 300,
        size: 7.5
      },
      8: {
        id: 8,
        sneakerId: 2,
        price: 290,
        size: 9.5
      },
      10: {
        id: 10,
        sneakerId: 3,
        price: 500,
        size: 6.5
      }
    },
    shoppingCart: {
      1: {
        id: 1,
        sneakerId: 2,
        userId: 11        
      }
    },
    follower: {
      1: {
        id: 1,
        sneakerId: 2,
        followerId: 11        
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    session: ["Incorrect email or password"]
  },
  session: { 
    id: 1 
  }
}
```
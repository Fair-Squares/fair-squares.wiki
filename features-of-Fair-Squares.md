# Fair Squares(FS) features 

Exists of the required building blocks we have already seen with many other chains such as Kusama, but giving it other properties and flows.


## Bonding Capital

Users can bond their capital on the platform interface, which will be a stable token(USD or EUR). This makes their capital available for a future investment in housing. The bond of the capital goes to the housing fund. This fund holds the entire amount of stable tokens of different users. All values ​​(investments) assigned by the users and the time of the investment are registered through the fund. 

Users can take out their capital any-time they want when it's not invested in a house.

**Requirements:**
* a Stable token 
* a Fund that hold all the funds and keeps track of amount, time bonded.
* a Fund that is allowed to invest that in real-esate, when passing governance.

## Adding homes

We expect homeowners and brokers to be able to list property on FS. This is a fraud sensitive topic because FS will become an open system. Before a house is fully placed and can be bid on, we expect that we can place checks with the necessary stakeholders such as notary and verifiers for approval and another quality check done by the fs-community. For the sake of hackathon we will not be focusing on the verification aspect.

_We will treat people listing their homes as trusted in this current stage._

**Requirements:**
- NFT Pallet
  - Create class within pallet for houses
  - Create a constant for Sqm price, maximum price for a house
  - People can list houses and say how big the house is, which will result in a base price.
  - The NFT's should be able to be 
- The house will be on the page of listed homes and the fund and it's stakeholders can decide to buy it up with **fast-track voting**


_For the hackathon we will not build functionality to verify currently if the house price or the actual house is valid or exists_







 
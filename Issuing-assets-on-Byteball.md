To start a user-defined asset on Byteball, you need to complete two steps
* Define your asset.  Asset definition is a special type of message (distinct from payments) that you send to the Byteball DAG
* Issue the asset by sending the 1st transaction that spends it

# Defining a new asset

See a sample of asset-defining transaction at https://github.com/byteball/headless-byteball/blob/master/play/create_asset.js.

To define a new asset you need a headless wallet. In your dependencies:
```
"dependencies": {
	"headless-byteball": "git+https://github.com/byteball/headless-byteball.git",
	"byteballcore": "^0.2.33",
	.....
}
```
In your module:
```
var headlessWallet = require('headless-byteball');
```
Then, call this function to create a new asset definition:
```
var composer = require('byteballcore/composer.js');
composer.composeAssetDefinitionJoint(my_address, asset, headlessWallet.signer, callbacks);
```
Here `my_address` is your address you use to post the asset-defining message, the address must be funded to pay at least the transaction fees (about 1000 bytes).

`asset` is a javascript object that describes the properties of your asset.  Here is an example:
```
var asset = {
	cap: 1000000,
	is_private: false,
	is_transferrable: true,
	auto_destroy: false,
	fixed_denominations: false,
	issued_by_definer_only: true,
	cosigned_by_definer: false,
	spender_attested: false
}
```
`cap` is the total number of coins that can be issued (money supply).  If omitted, the number is unlimited.

`is_private`: indicated whether the asset is private (such as blackbytes) or publicly traceable (similar to bytes).

`is_transferrable`: indicates whether the asset can be freely transferred among arbitrary parties or all transfers should involve the definer address as either sender or recipient.  The latter can be useful e.g. for loyalty points that cannot be resold.

`auto_destroy`: indicates whether the asset is destroyed when it is sent to definer address.

`fixed_denominations`: indicates whether the asset exists as coins (banknotes) of a limited set of denominations, similar to blackbytes.  If it is `true`, the definition must also include property `denominations`, which is an array of all denominations and the number of coins of that denomination:
```
var asset = {
	....
	fixed_denominations: true,
	denominations: [
		{denomination: 1, count_coins: 1e10},
		{denomination: 2, count_coins: 2e10},
		{denomination: 5, count_coins: 1e10},
		{denomination: 10, count_coins: 1e10},
		{denomination: 20, count_coins: 2e10},
		{denomination: 50, count_coins: 1e10},
		{denomination: 100, count_coins: 1e10},
		{denomination: 200, count_coins: 2e10},
		{denomination: 500, count_coins: 1e10},
		{denomination: 1000, count_coins: 1e10},
		{denomination: 2000, count_coins: 2e10},
		{denomination: 5000, count_coins: 1e10},
		{denomination: 10000, count_coins: 1e10},
		{denomination: 20000, count_coins: 2e10},
		{denomination: 50000, count_coins: 1e10},
		{denomination: 100000, count_coins: 1e10}
	]
};
```

`issued_by_definer_only`: indicates whether the asset can be issued only by definer address.  If `false`, anyone can issue the asset, in this case `cap` must be unlimited.

`cosigned_by_definer`: indicates whether each operation with the asset must be cosigned by the definer address.  Useful for regulated assets where the issuer (bank) wants to perform various compliance checks (such as the funds are not arrested by court order) prior to approving a transaction.

`spender_attested`: indicates whether the spender of the asset must be attested by one of approved attestors.  Also useful for regulated assets e.g. to limit the access to the asset only to KYC'ed users.  If `true`, the definition must also include the list of approved attestor addresses:
```
var asset = {
	....
	spender_attested: true,
	attestors: ["ADDRESS1", "ADDRESS2"]
};
```
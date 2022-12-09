Welcome to the sui-java-sdk wiki!

## SUI Java SDK roadmap


### 2023 Q1 
Complete samples for most API calls

### 2023 Q2
Windows Linux MacOS Android sample applications
Release Canidate

### 2023 Q3
Release v1.0.0


## How does it work

SUI Java SDK perform JSON RPC call to 'rpc.discover' to get list of available RPC methods from live SUI node.
class [SuiGate](https://github.com/ograysoft/sui-java-sdk/blob/main/src/main/java/org/ogray/sui/SuiGate.java) used for communcation with SUI using RPC calls.

After receiving response list of available methods provided to [SuiClassGenerator](https://github.com/ograysoft/sui-java-sdk/blob/main/src/main/java/org/ogray/sui/compiler/SuiClassGenerator.java) which generates sources of class [SUI](https://github.com/ograysoft/sui-java-sdk/blob/main/src/main/java/org/sui/SUI.java) overwriting its contents.

Here is example of auto-generated sources:

```
/**
   * sui_batchTransaction
   *   Create an unsigned batched transaction.
   Parameters:
      signer : the transaction signer's Sui address
      single_transaction_params : list of transaction request parameters
      gas : gas object to be used in this transaction, the gateway will pick one from the signer's possession if not provided
      gas_budget : the gas budget, the transaction will fail if the gas cost exceed the budget
   */
   public SuiJsonResponse sui_batchTransaction(String _signer,String _single_transaction_params,String _gas,String _gas_budget) {
      RpcSuiRequestWithParams req = new RpcSuiRequestWithParams("sui_batchTransaction", 1);
      req.addParam( _signer );
      req.addParam( _single_transaction_params );
      req.addParam( _gas );
      req.addParam( _gas_budget );
      String request = new JSONObject(req).toString();
      SuiJsonResponse reply = restTemplate.postForObject(endpoint, prepareRequest(request), SuiJsonResponse.class);
      return reply;
   }
```


Then it compiles on fly generated sources making SUI gateway available immediately for usage.

```
SUI sui = new SUI();
SuiJsonResponse resp = sui.sui_getObjectsOwnedByAddress(args[1]);
System.out.println(resp);
```









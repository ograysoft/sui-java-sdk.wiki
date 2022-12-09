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

Then it compiles on fly generated sources making SUI gateway available immediately for usage.

`  
SUI sui = new SUI();  

SuiJsonResponse resp = sui.sui_getObjectsOwnedByAddress(args[1]);  

System.out.println(resp);  
`







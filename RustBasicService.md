## Using Services in Rust - Example ??? ##

This example is a reimplementation of example 4 in Rust.  There's really not much to say here, as in the previous example the code is very similar to the code in the C++ version.

### The Service Provider (BasicServiceProvider) ###

For the provider, we first set up the request listener:

```rust
	struct MultiplicationServiceProvider {}

    impl GravityServiceProvider for MultiplicationServiceProvider {

        fn request(&self, service_id: String, data_product: &GravityDataProduct) -> GravityDataProduct {
            
            //Just to be safe. In theory this can never happen unless this class is registered with more than one serviceID types.
            if data_product.get_data_product_id() != String::from("Multiplication") {
                error!("Request is not for multiplication");
            }

            //Get the parameters for this request.
            let mut params = MultiplicationOperands::new();
            data_product.populate_message(&mut params);

            warn!("Request recieved {} x {}", params.multiplicand_a(), params.multiplicand_b());

            let result = params.multiplicand_a() * params.multiplicand_b();

            let mut result_pb = MultiplicationResultPB::new();
            result_pb.set_result(result);

            let result_dp = GravityDataProduct::from_id("MultiplicationResult");
            result_dp.set_data(&result_pb);
            result_dp
        }
    }
```

Once that's done, we can register it:

```rust
		let msp = MultiplicationServiceProvider {};
		gn.register_service(
				//This identifies the Service to the service directory so that others can
				// make a request to it.
				"Multiplication",
				//Assign a transport type to the socket (almost always tcp, unless you are only
				//using the gravity data product between two processes on the same computer).
				GravityTransportType.TCP,
				//Give an instance of the multiplication service class to be called when a request is made for multiplication.
				msp);

```

### The Requester (BasicServiceRequestor) ###

And for the requester, we setup the response listener:

```rust
	//After multiplication is requested, this class may be called with the result.  
	struct MultiplicationRequestor {}

    impl GravityRequestor for MultiplicationRequestor {

        fn request_filled(&self, _service_id: String, request_id: String, response: &GravityDataProduct) {

            //Parse the message into a protobuf
            let mut result_pb = MultiplicationResultPB::new();
            response.populate_message(&mut result_pb);

            GravityLogger::warn(format!("Async response recieved: {}: {}", request_id, result_pb.result()));
    
        }
    }
```
	
And then we make the asynchronous request that uses the listener:

```rust
		/////////////////////////////
		// Set up the first multiplication request
		MultiplicationRequestor requestor = MultiplicationRequestor {};
		
		let mult_request_1 = GravityDataProduct::from_id("Multiplication");
		Multiplication.MultiplicationOperandsPB.Builder params1 = Multiplication.MultiplicationOperandsPB.newBuilder();
		params1.setMultiplicandA(8);
		params1.setMultiplicandB(2);
		multRequest1.setData(params1);
		
		// Make an Asynchronous request for multiplication
		do {
			ret = gn.request("Multiplication", //Service Name
					 multRequest1, //Request
					 requestor, //Object containing callback that will get the result.
					 "8 x 2"); //A string that identifies which request this is.
			// Service may not be registered yet
			if (ret != GravityReturnCode.SUCCESS)
			{
				Log.warning("Failed request to Multiplication, retrying...");
				Thread.sleep(1000);
			}
		} while (ret != GravityReturnCode.SUCCESS);
```

And lastly, we make the synchronous request against the same service:

		/////////////////////////////////////////
		//Set up the second multiplication request
		GravityDataProduct multRequest2 = new GravityDataProduct("Multiplication");
		Multiplication.MultiplicationOperandsPB.Builder params2 = Multiplication.MultiplicationOperandsPB.newBuilder();
		params2.setMultiplicandA(5);
		params2.setMultiplicandB(7);
		multRequest2.setData(params2);

		//Make a Synchronous request for multiplication
		GravityDataProduct multSync = gn.request("Multiplication", //Service Name
								multRequest2, //Request
								1000); //Timeout in milliseconds

		if(multSync == null)
		{
			Log.critical("Request Returned NULL!");
		}
		else
		{
			Multiplication.MultiplicationResultPB.Builder result = Multiplication.MultiplicationResultPB.newBuilder();
			multSync.populateMessage(result);
			
			Log.message(String.format("5 x 7 = %d", result.getResult()));
		}

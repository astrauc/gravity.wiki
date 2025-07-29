## Rust Pub/Sub - Example ??? ##

This example is a reimplementation of example 2 in Rust.  

### The Publisher (RustProtobufDataProductPublisher) ###

The Rust publisher looks somewhat similar to the C++ version:  
```rust

fn main () {
   
    let gn = GravityNode::new();
    gn.init("ProtobufGravityComponentID");
  
    gn.register_data_product(
        //identifies the data product to the service directory so others 
        //can subscribe to it
        "BasicCounterDataProduct",
        //Assign a transport type to the socket (almost always tcp, unless you are only
        //using the gravity data product between two processes on the same computer)
         GravityTransportType::TCP);    

    let mut quit = false; 
    let mut count = 1;
    while !quit {   
        //create a data product to send across the network of type "BasicCounterDataProduct"
        let counter_data_product = GravityDataProduct::with_id("BasicCounterDataProduct");
   
        //Initialize our message
        let mut counter_data_pb = BasicCounterDataProductPB::new();
        counter_data_pb.set_count(count);
        
        //Put message into data product
        counter_data_product.set_data(&counter_data_pb);
        
        //Publish the data product
        gn.publish(&counter_data_product);

        //Increment count
        count += 1;
        if count > 50 { count = 1; }

        //Sleep for 1 second.
        std::thread::sleep(time::Duration::from_secs(1));
    }

    gn.wait_for_exit();  
}

```
The only big difference from C++ is how you create a gravity type, since there are no classes in Rust, only structs. The default constructor is called by <TYPE>::new() and ones that take a parameter are called by <TYPE>::with_<something>().


### The Subscriber (RustProtobufDataProductSubscriber) ###

As in the C++ version, we first need to define a subscription handler class:
Similar to how we define a subscription handler class in C++, we need to define a struct that impements GravitySubscriber methods.

```rust
    struct MySubscriber {}

    impl GravitySubscriber for MySubscriber {
        
        fn subscription_filled(&mut self, data_products: Vec<GravityDataProduct>) {
            
            for data_product in data_products.iter() {
                //Get the protobuf object from the message
                let mut counter_data_pb = BasicCounterDataProductPB::new();
                data_product.populate_message(&mut counter_data_pb)

                //Process the message
                SpdLog::warn(format!("Current count: {}", counter_data_pb.count()));    
            }
        }
    }

```

And then to use the subscriber:

```rust
    let mut gn = GravityNode::new();
    gn.init("ProtobufDataProductSubscriber");

    //This is just an example, you can have any other way to 
    //instantiate your own GravitySubscriber, as long as it impl GravitySubscriber trait
    let subscriber = MySubscriber {}

    //subscribe to the data product
    gn.subscribe("BasicCounterDataProduct", &subscriber);

    //Wait for us to exit (Ctrl-C or be killed)
    gn.wait_for_exit()

    gn.unsubscribe("BasicCounterDataProduct", &subscriber);
```
It is still pretty similar to the C++ version, but with structs and impl instead of classes and inheritance. The GravitySubscriber trait must be implemented for a struct when you pass it into the subscribe function.

Note that when calling subscribe, there is a borrow on the subscriber. This is so you pass by reference so if you want to have this subscriber unsubscribe or do something else the main function still has ownership of it.

One other key difference is that it does not seem likely that there will be the option for the subscription_filled method to be able to modify its struct. The reference passed in will always be &self, and not &mut self. Due to this if there is any field that you want to keep track of in the subscriber struct you should use Rust's [cell](https://doc.rust-lang.org/std/cell/)

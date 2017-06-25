Be sure to read [this](https://github.com/TheLastCylon/kisscpp/wiki/Examples) before attempting to run the examples.

This is a simple echo example to demonstrate the use of handlers.

## What are handlers?
Simply stated, they are the objects in a running process that get communications routed to them, for further processing. In other technologies/languages/solutions, they might be referred to as interfaces.

In this case, we have only one handler. It expects a single field 'message' with a value, the value will be echoed back to the client utilising the handler.

Below, is the main.cpp for the kc_echo application. It serves as a basic demonstration of the power we have available to us, through KISSCPP.

```cpp
// File  : main.cpp
// Author: Dirk J. Botha

#include "kc_echo.hpp"

int main(int argc, char* argv[])
{
  try {
    kc_echo app;
    app.run();
  } catch (std::exception& e) {
    std::cerr << "Exception: " << e.what() << "\n";
  }

  return 0;
}
```
Examine the code above for a while, I hope it's clear that kc_echo is a class name, and that it's being instantiated within the try block of our main function. Immediately after, the run method of that object is then executed.

Now consider the kc_echo class:
```cpp
// File  : kc_echo.hpp
// Author: Dirk J. Botha

#ifndef _KC_ECHO_HPP_
#define _KC_ECHO_HPP_

#include <boost/thread.hpp>
#include <kisscpp/server.hpp>
#include <kisscpp/logstream.hpp>
#include "handler_echo.hpp"

class kc_echo : public kisscpp::Server /// Step 1: Derive your application's main class, from kisscpp::Server
{
  public:
     kc_echo();
    ~kc_echo();

  protected:
    void registerHandlers(); /// This isn't stricly needed, I just like keep all my request-handler registreations in one place.

  private:
    kisscpp::RequestHandlerPtr echoHandler; /// Step 2: you need atleast one request Handler.
};

#endif
```
That's it, that is all you need in order to have a basic server set up. Now consider the implimentation of that class:
```cpp
// File  : kc_echo.cpp
// Author: Dirk J. Botha

#include "kc_echo.hpp"

//--------------------------------------------------------------------------------
kc_echo::kc_echo() :
  Server(1, "kc_echo", "0", false)
{
  kisscpp::LogStream log(__PRETTY_FUNCTION__);

  registerHandlers();
}

//--------------------------------------------------------------------------------
kc_echo::~kc_echo()
{
  kisscpp::LogStream log(__PRETTY_FUNCTION__);
  stop();
}

//--------------------------------------------------------------------------------
void kc_echo::registerHandlers()
{
  kisscpp::LogStream log(__PRETTY_FUNCTION__);

  echoHandler.reset(new EchoHandler()); /// Step 3. Instantiate your handler.
  register_handler(echoHandler);        /// Step 4. Register your handler.
}
```
That's it, all we need to do now, is implement the "echo" request handler. I follow a simple convention with handlers. I name the source files handler_ followed by the texctual id of the handler. i.e. With this example we'll have handler_echo.cpp and handler_echo.hpp. This serves to easily identify handlers from source file names.

Here is the EchoHandler class:
```cpp
// File  : handler_echo.hpp
// Author: Dirk J. Botha

#ifndef _HANDLER_ECHO_HPP_
#define _HANDLER_ECHO_HPP_

#include <iostream>
#include <string>
#include <unistd.h>

#include <kisscpp/logstream.hpp>
#include <kisscpp/request_handler.hpp>
#include <kisscpp/boost_ptree.hpp>
#include <kisscpp/request_status.hpp>

class EchoHandler : public kisscpp::RequestHandler  // Step 5. Derive your handler from kisscpp::RequestHandler
{
  public:
    EchoHandler() :
      kisscpp::RequestHandler("echo", "Will echo back what you send in.") // "echo" is the unique string that is used to identify your handler.
                                                                          // i.e. requests to your application, that have "kcm-cmd" set to "echo"
                                                                          // will cause this handler's run() method to be executed.
    {
      kisscpp::LogStream log(__PRETTY_FUNCTION__);
    }

    ~EchoHandler() {};

    void run(const BoostPtree &request, BoostPtree &response); // Step 6. You must override the run method from kisscpp::RequestHandler
  protected:
  private:
};

#endif
```
And now the last file you need for a complete kisscpp application.
```cpp
// File  : handler_echo.cpp
// Author: Dirk J. Botha

#include "handler_echo.hpp"

void EchoHandler::run(const BoostPtree &request, BoostPtree &response)
{
  kisscpp::LogStream log(__PRETTY_FUNCTION__);

  try {

    // This is where you build your response
    response.put("kcm-sts" , kisscpp::RQST_SUCCESS);                // Make sure to set kcm-sts to RQST_SUCCESS in the event of success
    response.put("you-sent", request.get<std::string>("message"));  // populate any aditional response parameters.

  } catch (boost::property_tree::ptree_bad_path &e) {

    log << "Exception: " << e.what() << kisscpp::manip::endl;
    response.put("kcm-sts", kisscpp::RQST_MISSING_PARAMETER); // Make sure to set "kcm-sts" to the appropriate error status.
    response.put("kcm-erm", e.what());

  } catch (std::exception& e) {

    log << "Exception: " << e.what() << kisscpp::manip::endl;
    response.put("kcm-sts", kisscpp::RQST_UNKNOWN);                    
    response.put("kcm-erm", e.what());

  }
}
```

This example is available in the kisscpp examples directory you should have in the source.
To compile it, run the **autogen.sh** script, also available in the **kc_echo** example directory, then do a **make**.
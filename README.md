# Luciferquotes
api for luciferquotes.shadowdev.xyz one random quotes from the character Lucifer Morningstar and other show characters site
# main
```cpp
#include "Luciferquotes.h"
#include <iostream>

int main() {
   Luciferquotes api;

    auto quotes = api.random_quotes().then([](json::value result) {
        std::cout << result<< std::endl;
    });
    quotes.wait();
    
    return 0;
}
```

# Launch (your script)
```
g++ -std=c++11 -o main main.cpp -lcpprest -lssl -lcrypto -lpthread -lboost_system -lboost_chrono -lboost_thread
./main
```


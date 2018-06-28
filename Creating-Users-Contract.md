
I have created a sample contract which can do actions like add new user, modify user name and tokens and get user details. This user object will have fields as account, username and tokens.

With adduser - on providing account, the add action will check if the user already exists in the system else will create a new user. 

With updateuser - on providing account , it will check if account exists and will modify the name and/or tokens

With getuser  - on providing account, this will check if user is there and will fetch user details like account, name and tokens
 
    /eos/build/contracts/users$ eosiocpp -o users.wast users.cpp 
    /eos/build/contracts/users$ eosiocpp -g users.abi users.cpp 

    /eos/build$ cleos set contract amracc contracts/users  -p amracc
     Reading WAST/WASM from contracts/users/users.wasm...
     Using already assembled WASM...
     Publishing contract...
     executed transaction: 1e7270ea37b83e5a98033e71d5cfe518012304ec3093c82aa95aa70a2fbef6de 5040 bytes 814  us
     eosio <= eosio::setcode {"account":"amracc", "vmtype":0,"vmversion":0, "code":"0061736d0100000e00600...
     eosio <= eosio::setabi      {"account":"amracc", "abi":"0e656f73696f3a3a6162692f312e3000e745f6e616d6...


     /eos/build$ cleos push action amracc adduser '{"account":"amracc","username":"amruser"}' -p amracc
     executed transaction: 4ffc98977bbefd26ef78e722b75fcea2d7  112 bytes  377 us
      amracc <= amracc::adduser              {"account":"amracc","username":"amruser"}
      warning: transaction executed locally, but may not be confirmed by the network yet

     /eos/build$ cleos push action amracc getuser '{"account":"amracc"}' -p amracc
     executed transaction: 5f56392cd305b82907a954ec125160085809a7516ab5a728e99f0507900ceecb  104 bytes  574 us
     amracc <= amracc::getuser              {"account":"amracc"}
     >> username is : amruserUser Tokens as : 10
     warning: transaction executed locally, but may not be confirmed by the network yet


    /eos/build$ cleos push action amracc updateuser  '{"account":"amracc","username":"amrupdateduser",   "usertokens":30}' -p amracc
    executed transaction: 102e02fb134f3c365642bdec8e5ab011729ffb8d7b858242818a37d570d7a565  128 bytes  518 us
    amracc <= amracc::updateuser           {"account":"amracc","username":"amrupdateduser","usertokens":30}
    warning: transaction executed locally, but may not be confirmed by the network yet

    /eos/build$ cleos push action amracc getuser '{"account":"amracc"}' -p amracc
    executed transaction: 5f06f32bf34fa5c2057e811409fb4c556d65095ff61d3802e7a7b16fc37b15cd  104 bytes  527 us
      amracc <= amracc::getuser              {"account":"amracc"}
     >> username is : amrupdateduserUser Tokens as : 30
     warning: transaction executed locally, but may not be confirmed by the network yet

   





# Steps to Restore Event store

1. Download the clear_data.sh file and run it
   
   `bash clear_data.sh`
2. Navigate to src directory of server in qmap-workspace and run IDP and WebAPI manually

   * Navigate to IDP and run
     `dotnet run /seed`
   * Navigate to WebAPI and run
      `dotnet run /setup`
    The Event store will be cleared.
3. Checkout to master and restart the services on both server and client side.
4. Download captable and get the path of it naviagte to data-load-tool on client packages folder
5. Change the path in development.json file of data-load-tool to the captable path you want to import
6. Then run yarn start in terminal
7. Viola!! Event store is restored and captable is imported successfully!
   
   

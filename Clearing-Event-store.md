# Steps to Restore Event store

1. Download the clear_data.sh file and run it
   
   `bash clear_data.sh`
2. Navigate to the src directory of server in qmap-workspace and run IDP and WebAPI manually

   * Navigate to IDP and run
     `dotnet run /seed`
   * Navigate to WebAPI and run
      `dotnet run /setup`
    The Event Store will be cleared.
3. Check out to master and restart the services on both server and client-side.
4. Download captable and get the path of it i
5. Change the path in the development.json file of data-load-tool to the captable path you want to import.
6. In the terminal navigate to data-load-tool on client packages folder then run yarn start in the terminal
7. Viola!! The event store is restored and captable is imported successfully!
   
   

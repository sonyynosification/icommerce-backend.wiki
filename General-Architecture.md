# Solutions overview
Since this is an MVP version, the design is simple. Customers are not required to login and they can actively look for 

# Database design
The database in this project is created and managed using `Liquibase`. Sample data is created via a `CommandLineRunner` which would trigger on application startup, for profile `init-sample`.
The DB design is as below
![image](https://user-images.githubusercontent.com/10216111/196999400-3fe28923-1c5f-4539-94db-dad03c94bc4e.png)


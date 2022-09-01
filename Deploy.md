# Server

## Docker
 ### Customizations
 To change ports you can edit them in [docker-compose.yaml](https://github.com/jihadkhawaja/MobileChat/blob/development-maui/src/MobileChat.Server/docker-compose.yaml#L9) file.

### To run docker
- Open [docker-compose.yaml](https://github.com/jihadkhawaja/MobileChat/blob/development-maui/src/MobileChat.Server/docker-compose.yaml#L9) file in MobileChat.Server directory and edit POSTGRES_PASSWORD
- Change DefaultConnection **Server** value in **appsettings.json** to postgres
```
"ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Port=5432;User Id=postgres;Password=yourpassowrd;Database=mobilechatdb;"
  }
```
to
```
"ConnectionStrings": {
    "DefaultConnection": "Server=postgres;Port=5432;User Id=postgres;Password=yourpassowrd;Database=mobilechatdb;"
  }
```
- Run it by `docker-compose up -d`



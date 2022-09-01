# Documentation

## Server

### Docker
 ##### Customizations
 To change ports you can edit them in docker-compose.yaml file.

##### To run docker
- Open docker-compose.yaml file in MobileChat.Server directory and edit POSTGRES_PASSWORD
- Change Server value in DefaultConnection to postgres eg: `Server=localhost -> server=postgres`
- Run it by `docker-compose up -d`



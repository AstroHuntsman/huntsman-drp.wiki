Ensure `docker` and `docker-compose` are installed. Then clone `huntsman-config` in a directory of your choice:
```
git clone https://github.com/AstroHuntsman/huntsman-config
```

Modify an example `.env` file from `huntsman-config/conf_files/drp` as required for your local setup. 

Pull the docker image(s):
```
docker-compose -f huntsman-config/conf_files/drp/docker-compose.yaml --env-file your-env-file.env pull
```
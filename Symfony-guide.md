# **Symfony installation with the 'Docker Skeleton LEMP' environment!**

1. Clone the repository:

    ```bash
    git clone https://github.com/Josee9988/Docker-Skeleton-LEMP.git
    ```

<p align="center">
  <img width="80%" height="80%" src="https://i.imgur.com/M3ccb7J.png" alt="clone the repo">
</p>

2. Go to the cloned project directory:

    ```bash
    cd Docker-Skeleton-LEMP
    ```

<p align="center">
  <img width="70%" height="70%" src="https://i.imgur.com/dxD6vzx.png" alt="go to project">
</p>

3. Modify the .env environment variables as you please.

<p align="center">
  <img width="70%" height="70%" src="https://i.imgur.com/8WunrsR.png" alt="Modify the .env environment variables as you please.">
</p>

4. **Build** the container

    ```bash
    docker-compose up -d
    ```

<p align="center">
  <img width="70%" height="70%" src="https://i.imgur.com/SeizgQn.png" alt="Build and test the container is successfully working">
</p>

5. **Test** the container is working

<p align="center">
  <img width="70%" height="70%" src="https://i.imgur.com/nAEEMyY.png" alt="test the container">
</p>

<p align="center">
  <img width="70%" height="70%" src="https://i.imgur.com/VuRt034.png" alt="test the container">
</p>

6. **Create** the **Symfony** application

[Symfony official installation guide](https://symfony.com/doc/current/setup.html)

    ```bash
    symfony new mySymfonyProjectName
    ```

7. **Move** the Symfony files to the main directory (as the Symfony app would have been created inside a directory and we want these files in the actual one, not inside a folder)

    ```bash
    cp mySymfonyProjectName/. . -R
    ```

<p align="center">
  <img width="70%" height="70%" src="https://i.imgur.com/2GPsbnL.png" alt="extract files">
</p>

8. Copy the .env configuration in the new .env file.

<p align="center">
  <img width="70%" height="70%" src="https://i.imgur.com/Sdjpa5c.png" alt="extract files">
</p>

9. **Test** to **run any command** inside the container.

```bash
docker exec -it myImportantSymfonyAppName-phpfpm bash # the name depends on the .env variable 'APPLICATION_NAME'
```

<p align="center">
  <img width="70%" height="70%" src="https://i.imgur.com/NsE3W0Q.png" alt="test command">
</p>

10. **Enjoy**

<p align="center">
  <img width="70%" height="70%" src="https://i.imgur.com/d0gcgA3.png" alt="test command">
</p>
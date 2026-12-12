# 📁 Portainer Data Directory

> [!IMPORTANT]
> **The standalone Portainer repository is deprecated.** Use the `portainer` preset in Plundarr and see the [Portainer data and configuration notes](https://github.com/scottgigawatt/plundarr/blob/main/docker/services/portainer/config/README.md).

The `data` directory serves as the `/data` directory for the Portainer container. It will automatically be used for Portainer's configuration and persistent data storage as specified by the Docker Compose configuration.

## ⚙️ Setup and Configuration

No additional setup is required for the `data` directory. It will be utilized by the Portainer container according to the configuration specified in the Docker Compose file.

Ensure that the necessary configurations, including any required environment variables or settings, are correctly applied to the `data` directory as per the Docker Compose configuration.

---

For more information about Portainer and its usage, refer to the [official documentation](https://www.portainer.io/documentation).

If you have any questions or need further assistance, feel free to reach out. Happy container management with Portainer! 🚀

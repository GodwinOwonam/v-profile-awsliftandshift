# VProfile

Spring MVC web app (Jakarta EE, WAR) used for AWS lift-and-shift exercises.

## Prerequisites

- JDK 17 or newer (compiled with `release 17`; tested on JDK 21)
- Maven 3.9+
- Docker with Docker Compose (for the local backing services)
- Servlet container for deployment: Tomcat 10+ (Jakarta Servlet 5/6; Tomcat 9 will not work)

## Technologies

- Spring MVC 6, Spring Security 6, Spring Data JPA
- Hibernate 6.4, Hibernate Validator 8 (Jakarta Validation)
- JSP
- MySQL 8
- Memcached
- RabbitMQ
- Elasticsearch 7.10 (REST client, HTTP port 9200)

## Local setup

1. Map the service hostnames the app expects (`src/main/resources/application.properties`):

   ```bash
   echo "127.0.0.1 db01 mc01 rmq01" | sudo tee -a /etc/hosts
   ```

2. Start the backing services:

   ```bash
   docker compose up -d
   ```

   | Service | Host | Port |
   |---|---|---|
   | MySQL 8 | db01 | 3306 |
   | Memcached | mc01 | 11211 |
   | RabbitMQ | rmq01 | 5672 (UI: 15672) |
   | Elasticsearch | localhost | 9200 |

   - MySQL loads `src/main/resources/db_backup.sql` on first start of an empty volume.
   - Elasticsearch needs `vm.max_map_count` >= 262144 on Linux: `sudo sysctl -w vm.max_map_count=262144`.

3. Build and test:

   ```bash
   mvn clean test
   mvn clean package   # produces target/vprofile-v2.war
   ```

4. Deploy `target/vprofile-v2.war` to Tomcat 10+.

## Database

- Dump file: `src/main/resources/db_backup.sql` (MySQL dump, imported automatically by Docker Compose).
- Manual import into an existing server:

  ```bash
  mysql -u <user_name> -p accounts < src/main/resources/db_backup.sql
  ```

## Provisioning scripts

- `userdata/`: shell scripts for AWS EC2 user data. Most target Amazon Linux (`dnf`/`yum`); only `tomcat_ubuntu.sh` targets Ubuntu.
- `ansible/`: Tomcat and app setup playbooks.
- `Jenkinsfile`: CI pipeline (needs Nexus, SonarQube and Jenkins tool config).

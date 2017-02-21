# Overview

The dashboard web application is backed by a PostgreSQL SQL database. The database engine is running on a dedicated virtual machine srv-postges (IP: 172.26.216.68). As ansible role `postgres` has been created to configure the server.

## Security
By default the the postgres database is only configured to accept connections from internal IP addresses. This access is controlled by iptables firewall and is configured via ansible.
Access to the `dashboard` database is is controlled by [postgres roles](https://www.postgresql.org/docs/9.1/static/sql-createrole.html).

* `dashboard` - full control
* `dashboard_read` - read only access

To grant a user access to the dashboard database:

1. User must be a valid local user on `srv-postgres` (usually configured via IPA), and able to login using ssh.
2. As a user with sudo privilages, login to `srv-postgres` and change to postgres user.

    $sudo su postgres
3. Run `psql`:

    $psql
4. Create the postgres user:

   \#CREATE USER \<username>;
5. Make the user a member of the appropriate role:

   \#GRANT \<rolename> TO \<username>;
6. Exit psql:

   \#\q

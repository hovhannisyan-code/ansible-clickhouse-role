Clickhouse
=========

An Ansible role that installs and configures ClickHouse, a columnar database management system.


Role Variables
--------------

clickhouse_version: The version of ClickHouse to install (default: "21.1.9.41-2").


Example Playbook
----------------

Including an example of how to use your role (for instance, with variables passed in as parameters) is always nice for users too:

    - hosts: servers
      roles:
         - { role: clickhouse }

License
-------

MIT

Author Information
------------------

Gor Hovhannisyan

## DAY1 
1. Core Foundations (Must Know)

Even with experience, revisiting the fundamentals ensures strong conceptual grounding.

# 1.1 Basics

- Understand Infrastructure as Code (IaC) principles.

- Ansible architecture: Control node, Managed node, inventory, modules.

- Ad-hoc commands:

- ansible all -m ping

- Using --limit and tags.

# Inventory:

- Static inventory (INI, YAML)

- Dynamic inventory (AWS, Azure, GCP, VMware)

- Inventory variables, host groups, group vars, host vars.

# Modules:

- File, user, package, service, command, shell, template, copy.

- Facts & Variables:

- Built-in facts

- Custom facts

- Variable precedence (host vars, group vars, extra-vars, etc.)

- YAML mastery:

- Anchors (&) and aliases (*)

- Merge strategies (<<:)

# 1.2 Playbooks

- Basic structure: hosts, tasks, vars, handlers.

- Handlers & notifications.

# Loops:

- with_items, with_dict, loop, loop_control.

- Conditionals: when

- Registering variables

- Tags and selective execution

- Error handling: ignore_errors, failed_when, block/rescue/always




### Why We Use Ansible

Ansible is an automation tool designed to simplify IT management and orchestration. Here are the main reasons organizations use it:

## 1. Infrastructure Automation

Manually configuring servers is time-consuming and error-prone.

Ansible allows you to automate server provisioning, configuration, and deployment.

Example:

Installing packages on 50 servers with a single command.

Configuring web servers, databases, and load balancers automatically.

Benefit: Consistency and speed.

## 2. Configuration Management

Ensures all systems maintain a desired state.

With Ansible, you can define how a server should look (packages, users, files, services).

Automatically enforces configurations across multiple systems.

Example: All web servers should have nginx 1.24 installed with a specific config file.

Benefit: Eliminates drift and human error.

## 3. Application Deployment

Automates the deployment of applications and updates.

Supports multi-tier deployments: web servers, app servers, and databases in proper sequence.

Can rollback if something fails.

Benefit: Faster, reliable, repeatable deployments.

## 4. Orchestration

Coordinates complex workflows across multiple systems.

Ensures tasks are executed in the right order, handles dependencies, and triggers actions.

Example:

Update database schema

Restart backend services

Update frontend web servers

Benefit: Reduces operational complexity in multi-system environments.

## 5. Agentless Architecture

Unlike Puppet or Chef, Ansible doesn’t require agents on target machines.

Uses SSH (Linux) or WinRM (Windows) to execute tasks remotely.

Benefit: Simplifies setup and maintenance.

## 6. Idempotency

Running the same Ansible playbook multiple times will not change the system if it’s already in the desired state.

Prevents accidental reconfiguration or duplicate changes.

Benefit: Safe automation, even in production environments.

## 7. Cross-Platform Support

Works across Linux, Windows, cloud instances, network devices, containers, and more.

Supports hybrid environments, where multiple OS and services coexist.

Benefit: One tool to manage all infrastructure.

## 8. DevOps & CI/CD Integration

Ansible integrates with Jenkins, GitLab, GitHub Actions, and other CI/CD pipelines.

Automates build, deploy, and rollback pipelines.

Benefit: Accelerates DevOps practices and reduces manual intervention.

## 9. Simplified Syntax

Uses YAML (human-readable) for writing playbooks.

Easy for developers, system admins, and network engineers to read and write.

Benefit: Reduces learning curve and improves collaboration.

## 10. Enterprise Capabilities

Ansible Tower/AWX provides:

Role-based access control (RBAC)

Job scheduling

Centralized logging

Graphical interface for orchestration

Benefit: Suitable for large-scale enterprise automation.



## Ansible Architecture: In Depth

Ansible is a declarative automation tool that allows you to configure systems, deploy applications, and orchestrate IT workflows. Its architecture is agentless, meaning it doesn’t require any software to be installed on the target machines beyond SSH (for Linux) or WinRM (for Windows).

Here’s a detailed overview:

# 1. Control Node

The control node is the central machine where you run Ansible commands, playbooks, and manage automation. Think of it as the brain of Ansible.

Key Points:

Hosts the Ansible installation.

Runs playbooks, executes modules, and manages orchestration.

Maintains inventory, variables, and configuration.

Communicates with managed nodes via SSH (Linux) or WinRM (Windows).

Can be a single server or a group of servers in Tower/AWX setups.

Responsibilities:

Parsing playbooks (YAML files) and translating them into tasks.

Looking up inventory to determine target hosts.

Selecting appropriate modules to execute.

Handling task execution order, handlers, and notifications.

Managing connection methods (SSH keys, password authentication, Kerberos, etc.).

# 2. Managed Nodes (Target Hosts)

These are the systems Ansible automates. They can be servers, network devices, cloud instances, or containers.

Key Points:

No special Ansible agent is needed; only SSH (Linux) or WinRM (Windows) is required.

Each node is identified by a hostname or IP in the inventory.

Receives commands from the control node and executes them.

Returns results back to the control node.

Responsibilities:

Execute Ansible modules or commands.

Report back status and results.

Maintain idempotency when modules run repeatedly.

# 3. Inventory

The inventory is a critical component that defines what machines Ansible manages.

Types of Inventory:

Static Inventory:

Hosts and groups defined in a text (INI) or YAML file.

Example:

[webservers]
web1.example.com
web2.example.com

[dbservers]
db1.example.com
db2.example.com


Dynamic Inventory:

Automatically fetches hosts from cloud providers (AWS, Azure, GCP), virtualization platforms, or custom scripts.

Supports groups and variables dynamically.

Inventory Variables:

Host variables (host_vars) – specific to a host.

Group variables (group_vars) – shared across a group.

Extra variables (-e) – passed at runtime, highest precedence.

Responsibilities:

Provides control node with the list of target hosts.

Supplies host-specific and group-specific variables.

Enables group-based orchestration (e.g., deploy to all web servers).

# 4. Modules

Modules are pre-built units of work that Ansible sends to managed nodes. They are the workhorses of Ansible.

Key Points:

Written in Python, but can also be in other languages.

Agentless execution: Control node copies modules to managed nodes temporarily.

After execution, modules return JSON output to the control node.

Types of modules:

Core Modules: Included with Ansible (file, user, yum, apt, service, copy, template, etc.).

Extras / Community Modules: Can be installed from Ansible Galaxy.

Custom Modules: Written by users for specific tasks.

Responsibilities:

Perform idempotent actions on target nodes.

Return results like success, failure, changed status.

Act as building blocks for tasks in playbooks.

# 5. Playbooks

While not strictly part of the “architecture” per se, playbooks are central to how Ansible operates.

Key Points:

Written in YAML.

Define what tasks to run, on which hosts, and in what order.

Can include:

Tasks

Variables

Handlers

Loops

Conditionals

Responsibilities:

Tell Ansible what to automate.

Orchestrate complex multi-tier deployments.

Ensure idempotency by repeatedly running tasks safely.

# 6. Handlers and Notifications

Handlers: Special tasks triggered only if a change occurs.

Notifications: Used to trigger handlers from tasks.

# 7. Connections

Ansible connects to managed nodes in several ways:

SSH (default for Linux/Unix)

Password authentication or key-based

Supports ControlPersist for speed

WinRM (Windows Remote Management)

Local (running tasks on the control node itself)

Docker / Chroot / Network device connections

# 8. Execution Flow

User runs playbook or ad-hoc command on the control node.

Control node parses inventory and determines target hosts.

Tasks are executed sequentially (or in parallel depending on strategy).

Modules are copied to managed nodes, executed, and results returned.

Handlers are triggered if notified.

Control node collects results and displays output in human-readable format.

Logs and callbacks can be sent to external systems (Slack, ELK, etc.).

## Example directory structure:
 inventory/
├── hosts.yaml
├── group_vars/
│   ├── all.yaml
│   ├── webservers.yaml
│   └── dbservers.yaml
└── host_vars/
    ├── web1.example.com.yaml
    └── db1.example.com.yaml

## Recommended directry structure
ansible_project/
├── inventory/
│   ├── hosts.yaml          # Static inventory
│   ├── dynamic_ec2.yml     # Dynamic AWS inventory config
│   ├── group_vars/
│   │   ├── all.yaml
│   │   ├── webservers.yaml
│   │   └── dbservers.yaml
│   └── host_vars/
│       ├── web1.example.com.yaml
│       └── db1.example.com.yaml
├── playbooks/
│   └── site.yml
├── roles/
│   ├── web/
│   │   └── tasks/main.yml
│   └── db/
│       └── tasks/main.yml
└── ansible.cfg


## 1. What is Inventory in Ansible?

An inventory is a list of hosts (managed nodes) that Ansible can manage.

Ansible uses inventory to know where to run tasks.

It can be static (manually defined) or dynamic (pulled from cloud providers).

Inventory Components:

Hosts → The actual machines or IPs.

Groups → Logical grouping of hosts (webservers, dbservers).

Variables → Parameters specific to hosts or groups (ansible_user, ansible_ssh_port, etc.).

## 2. Static Inventory

Static inventory is manually defined in INI or YAML files.

## 3. Dynamic Inventory

Dynamic inventory is pulled automatically from external sources, like cloud providers.

## 4. Inventory Variables

Variables can be assigned at:

All hosts

Group level

Host level

## 5. Group Hierarchy & Variables

Ansible allows nested groups and inheritance:
all:
  vars:
    ansible_python_interpreter: /usr/bin/python3
  children:
    datacenter1:
      children:
        webservers:
          hosts:
            web1.example.com:
            web2.example.com:
          vars:
            http_port: 80
        dbservers:
          hosts:
            db1.example.com:
          vars:
            db_port: 3306


## 6. Using Inventory in Ansible Commands
# Run ad-hoc command on webservers group
ansible webservers -m ping -i inventory.ini

# Run a playbook with specific inventory
ansible-playbook site.yml -i inventory.yaml

# Limit to a specific host
ansible-playbook site.yml -i inventory.yaml --limit web1.example.com


[What is Active Directory?](https://www.cyberark.com/what-is/active-directory/)

1. What exactly is “Active Directory” and are the key services it provides?

Active Directory is a directory service developed by Microsoft for Windows domain networks. It's essentially a centralized database that stores information and manages resources within a network environment.
Key Services Provided by Active Directory:

Authentication: It verifies the identity of users and devices accessing the network resources.
Authorization: It determines what resources users and devices can access based on their permissions.
Directory Services: It stores information about network objects like users, computers, printers, and more.
Policy Management: It allows administrators to apply and enforce policies across the network, such as security settings, application installations, and user configurations.
Replication: It ensures that changes made to the directory are synchronized across all domain controllers within the network.

2. What are the differences between a domain, forest, and tree in Active Directory?

Domain: A domain is a logical grouping of network objects (users, computers, devices) that share a common security database. It can represent a single organization or department within an organization.
Forest: A forest is a collection of one or more domains that share a common schema, configuration, and global catalog. It forms a security boundary within which users, computers, groups, and other objects are accessible.
Tree: A tree in Active Directory is a hierarchical structure of domains that share contiguous namespace. Each domain in a tree has a trust relationship with the root domain, allowing for authentication and resource access across the entire tree.

3.How can objects (e.g. users, devices) within a domain be grouped?

Objects within a domain can be grouped using various methods such as:

Security Groups: Used for assigning permissions to resources.
Distribution Groups: Used for sending emails or distributing information.
Organizational Units (OUs): Used for organizing objects within a domain based on administrative or logical criteria.


4. Explain the benefits of Active Directory, as you would to a family member.
Centralized Management: Simplifies administration by providing a single point of management for users, devices, and resources.
Security: Enables fine-grained control over access to resources, ensuring that only authorized users can access sensitive data.
Scalability: Scales easily to accommodate growing networks and organizations.
Redundancy and Fault Tolerance: Provides mechanisms for redundancy and fault tolerance through replication and multiple domain controllers.
Policy Enforcement: Allows for consistent application and enforcement of security policies, configurations, and software installations across the network.
https://chat.openai.com/share/af97ca3d-7276-496d-a57a-3abeb8344144

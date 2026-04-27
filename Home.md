# Kozen Pipeline 

Welcome to the **Kozen Pipeline Project Wiki**! 🎉  
This documentation is your gateway to understanding, exploring, and utilizing Kozen’s powerful capabilities for **automated task execution**, **Infrastructure as Code (IaC)**, **testing workflows**, and **data analytics**. Whether you're a developer, tester, DevOps engineer, or solution architect, Kozen is designed to streamline your workflows and accelerate innovation. 🚀

---

## **What is Kozen Pipeline?**

The **Kozen Pipeline** is an enterprise-grade task execution framework with specialized support for **IaC**, **testing automation**, and **dynamic pipelines**. Built on top of **Pulumi**, it enables seamless infrastructure deployment, testing, and data analysis through reusable JSON templates and a plugin-based architecture for extensibility.

As part of **Solution Assurance Utilities (SAU)**, Kozen provides a comprehensive ecosystem for automated testing and configuration-driven workflows. It ensures the deployment of dynamic, reliable, and secure environments tailored for your specific needs.

### **Key Features of Kozen Pipeline**
- **Dynamic Pipeline Execution:** Generate powerful CI/CD pipelines using user-defined JSON templates.  
- **Infrastructure as Code:** Simplify infrastructure deployment for MongoDB Atlas, Kubernetes, and other platforms.  
- **Testing Automation:** Run E2E, integration, and performance tests as part of your pipeline.  
- **Data Analytics:** Leverage MongoDB Charts for rich visualizations and analytics.  
- **Extensibility:** Plugin-based architecture for easy integration of stack, secret, and template managers.  
- **Orchestration Strategies:** Support for **sequential**, **parallel**, and **hybrid** task execution strategies.

---

## 🌟 **Quick Start**

Get started with the Kozen Pipeline to deploy infrastructure, execute tests, or customize your pipeline workflows.  

### Installation  
Kozen can be run as a standalone **CLI tool** or used as an **NPM package** in your project.  

```bash
# Clone the repository
git clone https://github.com/kozen-labs/engine.git
cd kozen-engine
npm install

# Execute a basic demo template
npm run dev -- --template=demo --config=cfg/config.json --action=deploy
```

---

## 🏗️ **Architecture Overview**

Kozen follows a modular design based on **Domain-Driven Design (DDD)** principles, ensuring scalability, maintainability, and extensibility. The architecture is divided into several layers:
1. **CLI Layer**: Entry point for executing pipeline commands.
2. **Controllers Layer**: Handles user requests and translates them into actions.
3. **Services Layer**: Contains core business logic and roadmap for execution.
4. **Components Layer**: Modular units for infrastructure provisioning, testing, and data processing.
5. **Models Layer**: Defines data structures and types.
6. **Utilities Layer**: Provides cross-cutting helpers for logging, dependency injection, etc.

![Kozen Architecture Layers](./images/kozen-architecture-Layers.jpg)

---

## 📜 **Core Concepts**

### **Templates**
At its heart, Kozen Pipeline is fueled by **JSON templates**, abstracting the complexity of IaC and enabling users to quickly configure and execute pipelines with ease.  

Templates consist of:  
- **Components**: Modular infrastructure or testing tasks.  
- **Input/Output Variables**: Data-driven resource management.  
- **Flexible Orchestration**: Sequential and parallel task coordination.  
- **Dynamic Variable Resolution**: Environment-based, reference-based, and secure values.  

📖 Learn more about templates: **[Template System](templates.md)**

### **Components**
Components are independent units that perform specific tasks, such as:  
- Provisioning MongoDB Atlas clusters (AtlasComponent)  
- Deploying Kubernetes resources (KubernetesComponent)  
- Executing shell commands (CLIComponent)  
- Calling external REST APIs (APIComponent)  
- Running automated tests (TestingComponent)  

The modular nature of components enables easy expansion through custom implementations. New components can be built using the standardized **KzComponent** interface, ensuring compatibility with the Kozen Engine.  

📖 Learn more about components: **[Component System](components.md)**  

### **Extensibility**
Kozen utilizes a **plugin-based architecture** for extensibility. Add new functionality by extending:  
- **SecretManager**: Implement secure storage and retrieval strategies (AWS Secrets Manager, MongoDB, Azure Key Vault, etc.)  
- **TemplateManager**: Support additional storage formats (file system, MongoDB, S3, Git repositories).  
- **StackManager**: Add orchestration providers (Pulumi, Terraform, etc.).  

📖 Learn how to extend Kozen: **[Contributing Guide](contributing.md)**  

---

## 💬 Community & Project Development

### **How to Report Issues**
Encounter a bug or have feedback on Kozen? Use the **GitHub Issues** section to share your thoughts, ideas, and bug reports.  

📢 **GitHub Issues**: [https://github.com/kozen-labs/engine/issues](https://github.com/kozen-labs/engine/issues)

### **Contribute to Kozen**
Kozen was built with extensibility in mind. Developers are welcome to create their custom components, managers, or even improve project documentation to help the Kozen community grow!  

📖 **Development Guide**: [Contributing & Development Guide](contributing.md)

---

## 🔮 Future of Kozen Pipeline

As Kozen evolves, it aims to become a next-generation Testing-as-a-Service (TaaS) platform. Upcoming features include:  
- **AI-Driven Component Recommendations**  
- **Multi-Cloud Support**  
- **Advanced Dependency Resolution**  
- **Real-Time Monitoring Dashboard**  
- **Template Marketplace** for sharing reusable pipeline definitions.  

![Next Generation Architecture](images/kozen-architecture-Next.jpg)

---

## 📰 Additional Resources

Explore the complete documentation to fully utilize Kozen’s features:  

- [Architecture](architecture.md)  
- [Project Scope](scope.md)  
- [Template System](templates.md)  
- [Component Development](components.md)  
- [Pipeline Execution](pipeline.md)  
- [Configuration Guide](configuration.md)  
- [Deployment](deployment.md)  

---

Kozen empowers teams to automate complex workflows, streamline testing pipelines, and manage dynamic infrastructure with ease. Built with ❤️ for automation enthusiasts and backed by MongoDB solutions, Kozen Pipeline is the future of task automation!  

🌐 Visit the **[GitHub Repository](https://github.com/kozen-labs/engine/wiki)** and join us in building a powerful automated testing world!
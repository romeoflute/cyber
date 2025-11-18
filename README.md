# **Cyber – AI-Powered Cybersecurity Analyzer**

The **Cyber** is a Cybersecurity Analyzer, an AI-powered web application that analyzes Python code for security vulnerabilities.  
It combines intelligent reasoning from OpenAI with high-precision static analysis from Semgrep to help developers find and fix issues quickly.

---

## 🚀 Features

### 🔍 AI-Powered Security Reasoning
Uses OpenAI’s latest models to:
- Understand code behavior and context  
- Explain vulnerabilities in plain language  
- Recommend actionable fixes  

### 🛡️ Semgrep Static Analysis
Integrates **Semgrep** for:
- Fast static scanning  
- Detection of common coding mistakes and security issues  
- Support for custom and community rulesets  

### 🌐 Full-Stack Web Application
Built with:
- **React / Next.js** frontend  
- **FastAPI** backend  
- **MCP (Model Context Protocol)** for tool calling  
- **Semgrep MCP server** for static code scanning  

### 🐳 Dockerized
- Backend and frontend fully containerized  
- Consistent Dev → Prod execution  

### ☁️ Cloud-Ready with Terraform
- Designed for deployment automation  
- Infrastructure-as-Code setup for cloud providers (AWS recommended)

---

## 🧠 Architecture Overview

```text
Frontend (Next.js / React)
        ↓
Backend (FastAPI)
        ↓
OpenAI Agent → Semgrep MCP → Semgrep Engine

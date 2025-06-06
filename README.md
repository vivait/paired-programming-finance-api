# 🏦 Bank Corp API Design Exercise


## Overview

Bank Corp is modernising their systems by building a RESTful API to support new frontend apps including a mobile banking app, React portal and dashboard, and third-party developer integrations. The API will sit on top of a Symfony stack using API Platform and Doctrine ORM.

You’ve joined the team as a senior dev to assist with building out the API.

We want to see how you requirement elicitation, coding and collaboration skills. I will act as product owner and tech lead in the exercise. 

## 🎯 Your Task

You are to provide the required API functions through a RESTful API using API Platform.

## ✅ Required Functionality

### 💁 For Members (Authenticated as Customers):

Any member over the age of 18 can:

- View and update their own personal information.
- View a list of their own accounts and balances.
- Create and View transactions on their accounts.

### 🏦 For Staff Members:

- View and update any customer's information, accounts, and transactions
- Create new customers.
- Can delete customers or their accounts.

## 🔐 Security Requirements

- Customers must only be able to access their own data.
- Staff can view any member's data.

## 🧠 Evaluation Focus

We’ll be looking at:
- API design quality (RESTful structure, DTO use, naming)
- Security implementation
- Voter logic and separation of concerns
- Collaborative skills
- Communication & reasoning — we’ll challenge some design decisions

# Aldea Workshop Management System

## Project Description

### Introduction

The project is a web application designed to serve the Aldea community—a center for contemporary art, design, and technology located in Bergen, Norway. The application bridges traditional craftsmanship and modern technology by providing interactive tools, resources, and services that allow users to engage with Aldea's workshop facilities and connect with other community members.

## Key Features

### 1. Cargo Box Generator

An interactive 3D tool that enables users to design custom cargo boxes with adjustable dimensions and material options. Users can:

- Adjust parameters such as width, height, depth, wall thickness, and frame size
- Visualize the box in real-time using Three.js for 3D rendering
- Generate a cut list of materials needed for the box construction
- Add required materials directly to their shopping cart for purchase

### 2. Materials Catalog

A comprehensive catalog of available materials at the workshop, including various sizes and types of pine planks and plywood sheets. Users can:

- Browse through different materials
- View detailed information about each material
- Add materials to their shopping cart

### 3. User Profiles

Users can create and manage personalized profiles, which include:

- Personal information such as name, contact details, and bio
- Skills and professions selection from predefined lists
- A showcase of projects they've worked on
- A list of machines they are proficient with

### 4. Projects Showcase

A dedicated section displaying projects created by the community. Each project includes:

- Project name and description
- Images and videos showcasing the project
- Details like year of creation, materials used, dimensions, and collaborators
- Integration with user profiles for attribution

### 5. Authentication and Authorization

Secure user authentication is implemented using Firebase Authentication, allowing users to:

- Sign up and log in securely
- Manage account details
- Access personalized content and features

### 6. Shopping Cart and Payments

An integrated shopping experience where users can:

- Add materials and products to a shopping cart
- Update quantities and view totals
- Proceed to secure checkout using Stripe integration for payment processing

### 7. Web Tools for Machines

Interfaces that allow users to interact with workshop machines remotely:

- **CNC Machine Interface**: Users can upload designs and manage CNC machine operations
- **3D Printer Interface**: Remote control of 3D printers, including uploading models and monitoring print status

### 8. Courses and Workshops

Information and enrollment options for various courses offered by Aldea, such as:

- Introduction to digital fabrication
- Workshops on specific techniques or tools
- Booking meetings or consultations

## Technologies Used

- **Frontend Framework**: SvelteKit for building a reactive and component-based user interface
- **3D Graphics**: Three.js for rendering interactive 3D models within Svelte components
- **Styling**: Tailwind CSS for utility-first CSS styling
- **Backend Services**: Firebase for:
  - **Authentication**: Secure user authentication flows
  - **Firestore Database**: Real-time database to store user profiles, materials, projects, and more
  - **Storage**: Hosting user-uploaded images and assets
- **Payment Processing**: Stripe API integration for handling secure payments
- **Image Optimization**: Imgix for responsive and optimized image delivery
- **Module Bundler**: Vite for fast development and production builds

## Project Structure

### src/routes
Defines the application's navigable pages using SvelteKit's file-based routing:

- `/webtools/cargo-box`: The Cargo Box Generator tool
- `/materials`: Materials catalog and detail pages
- `/projects`: Community projects listing and details
- `/profile`: User profile management
- `/cart`: Shopping cart functionality
- `/webtools/cnc`: CNC machine interface
- `/webtools/3d-printer`: 3D printer control interface

### src/lib
Contains reusable libraries, helper functions, and components such as authentication handlers and Firebase initialization.

### Components
Shared UI components like headers, footers, navigation menus, and layout containers for consistent styling.

## User Interaction Flow

### Exploration
Users can explore materials, tools, and projects without logging in.

### Registration and Login
To access personalized features, users can sign up and log in securely.

### Profile Management
Logged-in users can:
- Edit personal information
- Select their professions and skills
- Add projects and machines to their profiles

### Design and Visualization
Use the Cargo Box Generator to:
- Customize box dimensions and materials
- Visualize the design in 3D
- Generate cut lists for required materials

### Shopping Cart and Checkout
- Add materials from the catalog or Cargo Box Generator to the cart
- Review cart items, quantities, and prices
- Proceed to checkout with secure payment processing via Stripe

### Community Engagement
- Browse and learn from projects shared by other community members
- Connect with other users based on shared interests or skills

### Web Tools Access
- Interact with the CNC machine and 3D printer remotely
- Upload designs and manage machine bookings (available to authorized users)

## Goals and Purpose

The primary objectives of the system are to:

- **Empower the Aldea Community**: Provide tools and resources that enable artists, designers, and technologists to bring their ideas to life
- **Integrate Traditional and Modern Practices**: Combine traditional craftsmanship with modern digital fabrication techniques through interactive web tools
- **Facilitate Collaboration**: Create a platform where users can share their projects, collaborate, and learn from each other
- **Streamline Operations**: Simplify processes like material procurement, project planning, and machine usage within the workshop
- **Enhance Accessibility**: Allow users to engage with workshop resources remotely, expanding the reach and impact of Aldea's facilities

## Conclusion

This web application serves as a comprehensive platform tailored for the Aldea community. By integrating interactive design tools, a materials marketplace, user profiles, project showcases, and machine interfaces, the system enhances the collaborative and creative environment that Aldea fosters. It encapsulates the synergy between art, design, and technology, providing users with the resources and connections needed to innovate and create within a supportive community.



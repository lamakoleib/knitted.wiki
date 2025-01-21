# Project Outline
Knitted is a social platform inspired by Instagram and TikTok but tailored 
specifically for knitters, offering tools and features designed to enhance 
the knitting experience. It’s a space where knitters can connect, share their
work, and be inspired, with tools and features specifically designed for their craft.
Users can:
- **Share Patterns and Track Projects**: Users can upload and share their knitting 
patterns and track the progress of their projects all in one place.
- **Save Your Favorites**: Users can favorite posts, yarns, and patterns to save them for later, 
creating a personalized collection of inspiration and resources.
- **View Patterns Without Logging In**: Visitors can explore basic pattern information 
without needing to create an account, making it easier to discover what the platform offers.
- **Connect with the Knitting Community**: Users can interact with others by liking, commenting, 
and sharing ideas, just like on Instagram or TikTok, but with a focus on knitting. Users can also send 
direct messages to connect and collaborate.
- **Buy and Sell Patterns and Yarn**: Users can sell their patterns or yarn directly through the platform, 
providing an opportunity to support creators and access unique, high-quality materials.
- **Enjoy a User-Friendly Design**: The platform is easy to navigate, with a clean 
and simple layout, so anyone can use it, even if they’re not tech-savvy.
- **Secure Sharing Options**: Users can choose to keep their projects private or share them publicly with 
the community. The platform also prioritizes privacy and data security.

## Team Members and Their Roles
- **Brianna Bouassali**: Project Manager, Developer, UI/UX Designer.
- **Lama Koleib**: Build Manager, Developer, UI/UX Designer.
- **Zeynep Sevincel**: QA Manager, Developer, UI/UX Designer.

## Customer Information
- **Name**: Mohamed Shakir
- **Email**: [shakirmohamed253@gmail.com](mailto:shakirmohamed253@gmail.com)
- **Affiliation**: Personal acquaintance requesting a custom social platform for the knitting community.

## Objectives
- **Benefit 1**: A centralized platform for those who love to knit.
- **Benefit 2**: Simplified sharing and tracking of knitting projects.
- **Key Accomplishments**:
  - Implement features such as user authentication, pattern sharing, and community interaction.
  - Design a clean and intuitive UI for all users.
- **Criteria for Success**:
  - Complete all features planned.
  - Ensure the platform is easy to use and works as expected.
  - Have a fully functional and ready-to-launch product.

## Expected/Anticipated Architecture
- **Frontend**: Built using Next.js to ensure a responsive and modern user interface.
- **Backend**: Supabase for user authentication and real-time database features.
- **Messaging Broker**: PGMQ (Postgres Message Queues) for managing asynchronous operations like notifications.
- **Deployment**: Hosted on Vercel for fast and reliable service.
- **UI Components**: Styled using Shadcn; mockups and design prototypes created in Figma.
- **Project Management**: Using Notion to track tasks, assign responsibilities, and manage deadlines.

## Anticipated Risks
- **Technical Challenges**:
  - Scaling the backend to handle a growing user base.
  - Ensuring real-time features like notifications are implemented efficiently.
- **Timeline Constraints**:
  - Ensuring all necessary features are completed on time.

## Legal and Social Issues
- **Data Privacy**:
  - Ensuring user data is stored securely and complies to privacy laws.
- **Copyright**:
  - Addressing copyright issues for shared patterns and content.
- **Community Guidelines**:
  - Establishing clear guidelines to promote a positive community.

## Initial Plans for First Release, Tool Setup, etc.
- **First Release**:
  - Initial Features:
    - User sign-up, login, and profile management.
    - Follow other users and see followed posts in a personalized feed.
    - Interact with posts/projects (like, comment, favorite).
    - Search and browse knitting patterns, yarn, and projects.
- **Tool Setup**:
  - **Collaboration**: Supabase for database management, PGMQ for backend messaging.
  - **Deployment**: The application will be initially deployed using Vercel.
# Project Outline
Knitted is a social platform inspired by Instagram and TikTok but tailored 
specifically for knitters, offering tools and features designed to enhance 
the knitting experience. It’s a space where knitters can connect, share their
work, and be inspired, with tools and features specifically for them.
Users can:
- **Share Patterns and Track Projects**: Users can upload and share their knitting 
patterns and track the progress of their projects all in one place.
- **Save Your Favorites**: Users can favorite posts, yarns, and patterns to save them for later, 
creating a personalized collection of inspiration and resources.
- **View Patterns Without Logging In**: Visitors can explore basic pattern information 
without needing to create an account, making it easier to discover what the platform offers.
- **Connect with the Knitting Community**: Users can interact with others by liking, commenting, 
and sharing ideas. Users can also send direct messages to connect and collaborate.
- **Buy and Sell Patterns and Yarn**: Users can sell their patterns or yarn directly through the platform, 
providing an opportunity to support creators and access unique, high-quality materials.
- **Enjoy a User-Friendly Design**: The platform is easy to navigate, with a clean 
and simple layout, so anyone can use it.
- **Secure Sharing Options**: Users can choose to keep their projects private or share them publicly with 
the community.
- **Browsing without an Account**: Users can browse the site without having an account or being logged in to
get an idea of what the site is about.

## Team Members and Their Roles
All team members will work equally on the design and implementation of the website. We will continuously 
divide tasks evenly, with each member responsible for specific sections of the website as the project progresses.
Here are our more specific roles within the team:
- **Brianna Bouassali**: Project Manager, Developer, UI/UX Designer.
- **Lama Koleib**: Build Manager, Developer, UI/UX Designer.
- **Zeynep Sevincel**: QA Manager, Developer, UI/UX Designer.

## Customer Information
- **Name**: Mohamed Shakir
- **Email**: [shakirmohamed253@gmail.com](mailto:shakirmohamed253@gmail.com)
- **Affiliation**: Personal acquaintance requesting a custom social platform for the knitting community.

## Objectives
- **Benefit 1**: Create a centralized platform for knitting fans to access resources and interact 
with an active community.
- **Benefit 2**: Allow for smooth sharing and tracking of knitting projects, making it easier 
for users to organize, showcase, and monitor their progress.
- **Key Accomplishments**:
  - Implement essential features, including user authentication, profile management, pattern sharing, 
and community interaction through a messaging system.
  - Introduce advanced features, such as the ability to save favorite posts, yarns, and patterns, to 
provide users with a more personalized experience.
  - Create a secure marketplace where users can sell and buy patterns or yarn directly through the platform.
  - Create a clean and user-friendly interface that guarantees accessibility and engagement for users of 
all skill levels.
- **Criteria for Success**:
  - Successfully develop and implement all planned features, ensuring that they function smoothly across 
the platform.
  - Perform thorough testing to ensure that the platform is user-friendly, trustworthy, and meets 
the needs of the users.

## Expected/Anticipated Architecture
- **Frontend**: Built using Next.js to ensure a responsive and modern user interface.
- **Backend**: Supabase for user authentication and real-time database features.
- **Messaging Broker**: PGMQ (Postgres Message Queues) for managing asynchronous operations like notifications.
- **Deployment**: Hosted on Vercel for fast and reliable service.
- **UI Components**: Styled using Shadcn; mockups and design prototypes created in Figma.
- **Project Management**: Using Notion to track tasks, assign responsibilities, and manage deadlines.

## Anticipated Risks
- **Technical Challenges**:
  - **Scaling the Backend:** The backend must be able to manage more traffic and data without experiencing any 
slowdowns when more users join the platform. This implies that in order to maintain the platform's functionality, 
we might need to enhance the way the system manages large loads, stores data, and processes requests.
  - **Adding Real-Time Features:** Features like notifications and messaging need to work instantly, so users 
don’t experience delays. Implementing these features requires careful planning to ensure they work efficiently 
without causing issues for the rest of the platform.
- **Timeline Constraints**:
  - **Completing Features on Time:** With so many planned features, it will be difficult to guarantee that each one 
is designed, developed, and tested within the time constraints. Staying organized and sticking to deadlines will be essential to 
achieve our goals.

## Legal and Social Issues
- **Data Privacy**:
  - Guarantee that all user data, including personal information and activity logs, is safely stored and protected 
from unauthorized access. This involves implementing encryption, secure authentication methods, and strong database security.
- **Copyright**:
  - Addressing potential copyright issues that could come up when users post knitting patterns, designs, or other content 
on the platform. This includes verifying the ownership of uploaded patterns in order to prevent unauthorized use of copyrighted material.
- **Community Guidelines**:
  - Establishing and implementing clear community guidelines to encourage respectful and positive interactions between users. 
This includes guidelines for acceptable behavior, content sharing, and responding to harmful actions.
  - Creating a reporting system in which users can flag inappropriate content or behavior, with processes set up to quickly 
review and address these reports.

## Plans for First and Second Term Release, Tool Setup, etc.
- **First Term Release**:
    - **User Sign-Up, Login, and Profile Management:** Users can create accounts, log in securely, and manage their personal 
profiles, including adding pictures, bio descriptions, and customization options to improve the user experience.
    - **Follow System and Personalized Feed:** Allow users to follow other users and see posts from followed users in a personalized feed. 
The feed will dynamically update based on user activity and preferences.
    - **Interaction with Posts and Projects:** Provide users with options to interact with posts or projects, such as liking, commenting, 
and adding them to their favorites.
    - **Search and Browse Functionality:** Implement a comprehensive search tool that lets users explore knitting patterns, yarn, and projects 
based on categories, tags, or keywords.
    - **Yarn Page:** Implement a page specifically for browsing and discovering yarn options. Users can explore different types of yarn, brands, 
and user reviews.
    - **Patterns Page:** Include a dedicated page where users can explore a wide range of knitting patterns. This page will feature options to 
filter by categories, popularity, and more, making it easier for users to find patterns that suit their needs.
    - **Track Your Progress:** Include a feature for users to track their progress on knitting projects. Users can set goals, log updates, and 
add notes or photos to document their journey.
- **Second Term Release**:
    - **Private Messaging:** Introduce a feature for users to privately message each other to allow direct communication and collaboration.
    - **Profile Privacy Options:** Implement an option for users to make their profiles private, restricting access to their posts and profile 
details to only approved followers.
    - **Limited Access Without an Account:** Allow visitors to browse parts of the website without logging in or creating an account.
    - **Buy/Sell Yarn and Patterns:** Develop a marketplace where users can buy and sell yarn and patterns.
    - **Advanced Filtering and Sorting:** Enhance the Patterns Page and Yarn Page with advanced filtering options to make it easier for users to 
find what they are looking for.
    - **Content Moderation Tools:** Implement tools for users to report inappropriate content or spam.
    - **Improved Interaction Features:** Add group or forum functionality where users can join knitting communities based on shared interests, such as specific types of patterns or yarn.
- **Tool Setup**:
  - **Collaboration**: Supabase for database management, PGMQ for backend messaging.
  - **Deployment**: The application will be initially deployed using Vercel.
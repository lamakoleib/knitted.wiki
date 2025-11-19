<table>
  <thead>
    <tr>
      <th>Team Member</th>
      <th>Contribution Details</th>
      <th>Time Spent</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Brianna Bouassali</strong></td>
      <td>
        <ul>
          <li>Made the Login UI page.</li>
          <li>Wrote test unit cases using Jest for several important components, including the login form, signup form, server actions, and middleware.</li>
          <li>Implemented the UI for the post description page, allowing users to view the full details of a post, and created the UI for the edit post page where users can update their project information.</li>
          <li>Made the search page, where users can search for profiles and click on them to view their details. Improved it by making the search work in real-time, so results show up instantly as the user types.</li>
          <li>Handled routing for the app, making sure when users click on the navbar links or buttons, they are properly taken to the correct pages.</li>
          <li>Hooked up the post description page to the database so that when a user clicks on a post, it pulls the correct post description from the database and displays it on the project page.</li>
          <li>Added a dropdown menu to each post with several options including “Edit Post”. When the user clicks “Edit Post”, it redirects them to a separate edit page, where they can update the post information, and these changes are then saved back to the database.</li>
          <li>Fixed UI/UX bugs, including the comment count issue where hovering over a post now displays the correct number of comments, and resolved problems with profile pictures not appearing properly in profile search results.</li>
          <li>Documented everything in our Wiki, including project designs, requirements, and scope.</li>
          <li>Contributed to the UI designs on Figma for pages like the profile page, feed page, search/explore page, yarn general and info page, etc.</li>
          <li>Designed and implemented the notifications page.</li>
        </ul>
      </td>
      <td>Spent around 10–15 hours per week consistently throughout the semester, following an agile development approach with continuous integration.</td>
    </tr>
    <tr>
      <td><strong>Lama Koleib</strong></td>
      <td>
        <ul>
          <li>Designed database ER diagram and set up database in Supabase.</li>
          <li>Designed mockups for cards, profile page, patterns page, and other features using Adobe Illustrator, Photoshop, and Figma.</li>
          <li>Implemented UI/UX best practices while designing user flow.</li>
<li>Implemented initial database server actions.</li>
<li>Implemented initial GH action for builds.</li>
<li> Implemented login / sign up pages with authentication.</li>
<li> Implemented end-to-end authentication.</li>
<li> Implemented user data side bar information.</li>
<li> Added animations with custom transition delay for login page.</li>
<li> Implemented profile details page, place holder profile pages, and follow / unfollow action. </li>
<li> Implemented final profile page structure.</li>
<li> Implemented the feed page, using complex SQL statements to join data from multiple tables to fetch the users' followings' posts.</li>
<li> End-to-end implementation for uploading posts.</li>
<li> Updated profile pages to use real posts.</li>
<li> Added dynamic feed content based on followed users.</li>
<li> Implemented interactions with posts like likes / comments etc.</li>
        </ul>
      </td>
      <td>Spent around 15 hours weekly.</td>
    </tr>
    <tr>
      <td><strong>Zeynep Sevincel</strong></td>
      <td>
        <ul>
          <li>Designed mock-ups for sign in/sign up using Figma.</li>
          <li>Wrote test unit cases using Jest.</li>
          <li>Contributed to UI.</li>
          <li>Added comments.</li>
          <li>Created system design for follow/unfollow functionalities.</li>
          <li>Setup authentication emails for sign up on Supabase.</li>
        </ul>
      </td>
      <td>Spent around 10 hours weekly.</td>
</td>
    </tr>
  </tbody>
</table>

<h2>First Term Challenges Encountered</h2>
<p>Here’s a list of some of the issues we had to consider and resolve:</p>
<ul>
  <li><strong>Writing unit tests:</strong> Creating test cases using Jest for our main components took more time than we thought especially since none of us had much experience with it. We had to figure out how to mock the backend properly in our tests and make sure everything worked the same way it would in the real app.</li>
  <li><strong>Keeping the UI consistent:</strong> We ran into issues where pages didn’t look the same or match our designs and some Shadcn UI components didn’t look right or weren’t aligned properly across different pages. We spent time making sure everything was styled the same and looked clean, just like our Figma designs.</li>
  <li><strong>Setting up continuous integration:</strong> At first, we didn’t have CI set up, so when we pushed new code, sometimes things would break, and we wouldn’t notice right away. We fixed this by adding CI, which runs automatic builds and tests every time we push changes. This helped us catch problems early and kept the project stable.</li>
  <li><strong>Fixing small but important bugs:</strong> We had several bugs that we had to fix including a bug where the comment count wasn’t showing the right number when users hovered over a post. We fixed that so it always shows the correct number. There was also a problem with profile pictures not showing up in search results. We figured it was an issue with how we were fetching and displaying the images, and we fixed it.</li>
</ul>

<h2>First Term Accomplishments</h2>
<p>We achieved most of what we planned for the first semester. We completed the main features that were part of our first-term scope. <strong>Here's what we finished:</strong></p>
<ul>
  <li><strong>User Sign-Up, Login, and Profile Management:</strong> Users can create accounts, log in securely, and customize their profiles by adding/editing posts with specific project descriptions.</li>
  <li><strong>Follow System and Personalized Feed:</strong> Users can follow/unfollow others and see posts from the people they follow in a personalized feed that updates based on activity.</li>
  <li><strong>Search and Browse Functionality:</strong> Users can search for other profiles.</li>
  <li><strong>Interaction with Posts and Projects:</strong> Users can like and comment on posts.</li>
</ul>
<p><strong>What we haven’t finished yet:</strong></p>
<ul>
  <li>Favoriting projects/posts has not been started.</li>
  <li>The Yarn Page has not been started.</li>
  <li>The Patterns Page is in progress but not finished.</li>
</ul>
<p>Overall, we’re happy with what we’ve accomplished so far, and we plan to complete the remaining features in the second semester.</p>

<h2>Plan for Second Term</h2>
<p>
For the second semester, we plan to start by finishing the features we didn’t complete in the first term. This includes adding the favorites feature for posts and completing both the Patterns Page and the Yarn Page. After that, we will focus on new features, such as private messaging so users can chat with each other, profile privacy settings to control who can view their profiles, and a notifications tab where users can see updates like new followers, comments, and likes. We also plan to enhance the settings page to give users more options for managing their accounts and privacy. In addition, we want to allow visitors to browse parts of the site without needing to create an account. Other features we’re planning to include are a buy/sell marketplace for yarn and patterns, and tools for reporting inappropriate posts or comments. Lastly, we want to improve the search page by adding an explore section to help users discover new patterns, projects, and profiles.
</p>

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
          <li>Implemented the full Home page, including UI, functionality and integration with backend data.</li>
          <li>Implemented the entire Notifications page, including backend logic so users receive notifications for new followers, likes on their posts, comments on their posts, and when they are tagged on a post.</li>
          <li>Implemented the frontend for both the Yarn page and the Patterns page, ensuring proper navigation, layout and UI consistency.</li>
          <li>Fixed the follow/unfollow button so it updates in real time without needing a refresh.</li>
          <li>Added error handling improvements across multiple areas of the application.</li>
          <li>Implemented the tagging feature that allows users to tag each other on posts.</li>
          <li>Implemented the delete button for posts, allowing users to remove their own posts.</li>
          <li>Fixed multiple issues with the search page, including reload issues and handling how results load and refresh.</li>
          <li>Implemented the delete comment functionality, allowing users to delete comments on posts.</li>
          <li>Removed the search bar on mobile when the app is accessed as a PWA to fix layout issues.</li>
          <li>Implemented and expanded the Settings page, adding functionality and improving the design.</li>
          <li>Fixed various mobile view issues across multiple pages to improve responsiveness.</li>
          <li>Documented everything in our Wiki, including project designs, requirements and scope.</li>
          <li>Contributed to the UI designs on Figma for multiple pages.</li>
        </ul>
      </td>
      <td>Approximately 15 hours weekly.</td>
    </tr>
    <tr>
      <td><strong>Lama Koleib</strong></td>
      <td>
        <ul>
          <li>Integrated live knitting pattern data using the Ravelry API for patterns</li>
          <li>Integrated live yarn data using the Ravelry API for the yarns page and mapped weights and brand names correctly</li>
          <li>Mapped pattern data to show designer names, categories, and pattern details</li>
          <li>Fixed image loading by extracting first_photo and photos from API</li>
          <li>Removed unreliable yarn weight filtering for patterns page so it can search by category only </li>
          <li>Used data normalization to group Ravelry categories into simpler user-friendly labels</li>
          <li>Handled API errors, missing fields, and created smooth fallback UI</li>
          <li>Implemented API fetch optimization using AbortController and dynamic no-cache mode</li>
        </ul>
      </td>
       <td>Approximately 30 hours weekly.</td>
    </tr>
    <tr>
      <td><strong>Zeynep Sevincel</strong></td>
       <td>
        <ul>
          <li>Implemented the Save Project feature.</li>
          <li>Implemented the Archive Project feature.</li>
          <li>Handled all QA for the project, including writing, fixing, and updating all relevant Jest tests across pages, components and backend actions.</li>
        </ul>
      </td>
      <td>Approximately 15 hours weekly.</td>
    </tr>
  </tbody>
</table>

<h2>Second Term Challenges Encountered</h2>
<p>Here’s a list of some of the issues we ran into during the second term:</p>
<ul>
  <li><strong>Keeping tests updated:</strong> As we added new features, a lot of our old test cases started failing. We had to update or rewrite tests and learn how to mock the backend properly so tests would pass consistently.</li>

  <li><strong>Real-time updates:</strong> Features like follow/unfollow, notifications, and deleting posts or comments needed to update right away on the screen. At first, the UI sometimes showed old data until we fixed how we refreshed the state on each page.</li>

  <li><strong>Mobile and PWA issues:</strong> When we turned the app into a PWA and tested more on phones, we found layout problems such as the iOS search bar covering content and some pages not resizing well. We had to change the layout and hide some elements on mobile.</li>

  <li><strong>Error handling:</strong> More edge cases appeared, like trying to delete something that was already gone or quickly clicking follow/unfollow. We added better error handling so the app wouldn’t break and instead show a safe message or fallback.</li>

  <li><strong>Coordinating shared features:</strong> Many new features touched the same components (feed, profile, search, notifications), which sometimes caused conflicts. We had to communicate more, split work into smaller tasks, and test together before merging.</li>
</ul>

<h2>Second Term Accomplishments</h2>
<p>In the second semester, we focused on completing core features, improving performance, and polishing the overall user experience. <strong>Here’s what we finished (updates we're done by November 30):</strong></p>
<ul>
  <li><strong>Home Page:</strong> Built the full Home page with a clean layout, proper navigation and integration with backend data.</li>

  <li><strong>Notifications System:</strong> Implemented a complete Notifications page where users get updates for new followers, likes, comments and being tagged on posts.</li>

  <li><strong>Yarn and Patterns Pages:</strong> Completed both the UI and backend logic for the Yarn and Patterns pages, ensuring the pages load the correct data and stay consistent across the app.</li>

  <li><strong>Real-Time Follow/Unfollow:</strong> Updated the follow/unfollow functionality so changes appear instantly without refreshing the page.</li>

  <li><strong>Tagging, Saving and Archiving Posts:</strong> Added tagging so users can tag each other on posts, added the ability to save posts for later, and implemented an archive feature so users can hide posts without deleting them.</li>

  <li><strong>Post and Comment Deletion:</strong> Added delete buttons for posts and comments, allowing users to fully manage their content.</li>

  <li><strong>Improved Search and Error Handling:</strong> Fixed multiple bugs with the search page, improved how results load, and added stronger error handling across the app.</li>

  <li><strong>Settings, Mobile and PWA Improvements:</strong> Expanded the Settings page both frontend and backend, and fixed layout issues on mobile and PWA, including removing the mobile search bar when needed.</li>

  <li><strong>Added More Test Cases:</strong> Wrote additional tests to support new features, updated old ones that broke after refactors and improved backend mocking for more reliable results.</li>
</ul>
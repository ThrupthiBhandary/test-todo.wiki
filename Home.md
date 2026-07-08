import React, { useState } from 'react';

const Navbar = () => {
  const [isDropdownOpen, setIsDropdownOpen] = useState(false);

  const handleLogoutClick = () => {
    // Add logout logic here
    console.log('Logout clicked');
    setIsDropdownOpen(false);
  };

  return (
    <nav>
      <div className="logo">Logo</div>
      <button onClick={() => setIsDropdownOpen(!isDropdownOpen)}>
        Menu
      </button>
      {isDropdownOpen && (
        <ul className="dropdown">
          <li><a href="#">Profile</a></li>
          <li><a href="#" onClick={handleLogoutClick}>Logout</a></li>
        </ul>
      )}
    </nav>
  );
};

export default Navbar;
# AI Agent Log

## Issue
AI: Update src/components/Navbar.jsx

Time:
2026-07-08 21:08:31

Branch:
ai-fix-1783525108

Pull Request:
https://github.com/ThrupthiBhandary/test-todo/pull/169

Task:
UPDATE_FILE

Files:
['src/components/Navbar.jsx']

AI Review:

Summary:
Added a logout button to Navbar component.
Suggestions:
- Use const for better readability.
- Add event listener in constructor for cleaner code.

----------------------------------------


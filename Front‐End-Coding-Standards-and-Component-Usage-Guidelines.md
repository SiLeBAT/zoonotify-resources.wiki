
Contents
# Overview	
# Coding Style Standards	
# Contribution Guidelines	
# Shared Component Architecture	
## (Page Name)MainComponent	
## Layout Component	
## Sidebar Component	
## Main Content Component	
## Data Flow and Management	
# Naming Standards for Translation Files	
## Translation Key Conventions	

-----------------------------

**Overview**
This document serves as a definitive guide for coding standards, shared component usage, and internationalization practices within our front-end codebase. It details conventions on structuring components, handling data, styling, naming translation keys, and other best practices that ensure maintainability, consistency, and seamless internationalization across the application.
By adhering to these guidelines, developers can create a cohesive and efficient development environment that supports scalability and collaborative efforts.

**Coding Style Standards**

1.	Functional Components: Use arrow function syntax consistently.
2.	TypeScript Interfaces: Define props and state outside the component body.
3.	Props Destructuring: Destructure props in the function signature for clarity.
4.	Explicit Return Types: Use JSX.Element or React.ReactElement as return types.
5.	Hooks: Utilize React hooks for state management and lifecycle methods.
6.	Styling: Prefer styled components or CSS modules over inline styles.
7.	Material-UI Styles: Use the sx prop judiciously to avoid performance issues.
8.	TypeScript Usage: Use interfaces for props and avoid any type for full TypeScript benefits.
9.	Code Organization: Maintain separation of concerns and organize imports by type and name.
10.	Accessibility: Ensure interactive elements have descriptive aria-label attributes.
11.	Internationalization: Use useTranslation hook for text content and maintain organized keys.
12.	State Management: Use state hooks and consider useReducer or context for complex state.
13.	Performance: Utilize React.memo for pure components and optimize component renders.
14.	Readability: Comment on complex logic or side effects and maintain consistent indentation.


**Contribution Guidelines**
1.	Ensure all components and hooks follow the outlined standards and guidelines.
2.	Document new components and hooks with comments explaining their purpose and usage.
3.	Write meaningful commit messages that clearly describe changes and follow our commit message conventions.
4.	Submit pull requests with a summary of changes and reference to any related issues.

**Shared Component Architecture**
Our application utilizes a shared Layout component that integrates a SidebarComponent and a MainContentComponent. These components are designed to be flexible, receiving specific content and data as props to display what is needed for each page.

_(Page Name)MainComponent_
Purpose
Serves as the main container for the (Page Name) page.
Composes the page using the shared Layout component with specific sidebar and main content.
Usage of Shared Components
Utilizes the Layout component for consistent structure across the application.
Injects (Page Name)SideContent for the sidebar and (Page Name)MainContent for the main content.
Data Handling
Employs the use(Page Name)PageComponent hook for data management, providing a clear separation of concerns.
_Layout Component_
Purpose
Acts as a structural template for pages, integrating both the sidebar and main content.
Location
Resides in the shared directory as a common component used across different pages.
Props
side: ReactNode for the sidebar content.
sidebarTitle: String for the sidebar's title.
main: ReactNode for the main content area.
_Sidebar Component_
Purpose
Displays navigational elements or filters relevant to the current page.
Location
Stored within the shared directory, indicating its reuse across layouts.
Props
showFilters: Boolean controlling sidebar content visibility.
handleFilterBtnClick: Function to toggle showFilters.
title: String for the sidebar's title, dynamic based on the page context.
children: Additional JSX elements or components within the sidebar.
Features
Collapsible behavior for screen space optimization.
Flexible to accommodate various child components.
Interactive button to indicate and toggle sidebar state.
_Main Content Component_
Purpose
Primary container for page-specific content.
Props
Receives children, the content elements specific to each page.


**Data Flow and Management**
Side Content: Managed within (Page Name)SideContent or similar components for modularity.
Main Content: Handled within (Page Name)MainContent or equivalent components for focused data management.
State and Props: Managed at the Layout level or higher and passed down as props for a single source of truth.

**Naming Standards for Translation Files**
To ensure consistency and ease of use across our internationalized application, we have established naming standards for translation keys. These standards help developers quickly identify which text elements correspond to which parts of the application.

**Translation Key Conventions**
Descriptive and Readable: Keys should be descriptive enough to indicate their purpose or the content they represent within the application.
Upper Snake Case: Use UPPER_SNAKE_CASE for keys to maintain uniformity and enhance readability.
Prefixing: Prefix keys with the name of the feature or page they belong to, followed by a description of their purpose or the UI element they correspond to.
No Duplicates: Ensure that keys are unique across the application to avoid conflicts and unintended behavior.
Nested Structure: Use a nested JSON structure for complex sections or when grouping is needed to represent hierarchical relationships.
 
In this structure:
"PREVALENCE" is the feature prefix.
"TITLE", "DESCRIPTION", and "FILTER_SETTINGS" are descriptive suffixes indicating the usage of these translations within the feature.
By following these conventions, developers can easily locate and understand the context of translation keys, which streamlines the process of adding or editing localized text.

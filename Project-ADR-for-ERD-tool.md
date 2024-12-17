# ADR: Using draw.io for Output ERDs

**Goal**: [Entity-Relationship Diagrams (ERDs) are essential for visualizing database structures and relationships during system design and development. We need to make a decision for choosing a tool to crease ERD]

**Date**:[11/17/2024]

**Status**: [Accepted]

***

### Context
Entity-Relationship Diagrams (ERDs) are essential for visualizing database structures and relationships during system design and development. We need a tool that meets the following criteria <br>
1. Ease of Use: Simple interface and quick learning curve for team members.
2. Collaboration: Ability to share and edit diagrams collaboratively.
3. Cost-Effective: Free or low-cost tool to avoid additional budget allocation.
4. Export Options: Ability to export diagrams in multiple formats.
After evaluating various tools like Lucidchart, Visio, and Creately, draw.io was selected due to its cost-effectiveness and simplicity. Lucidchart offers robust collaboration features but comes with licensing costs that do not align with our budget constraints. Microsoft Visio is feature-rich but requires a license, making it less accessible to all team members. Creately has good collaboration tools but its free-tier limitations hinder its usability for larger or more complex projects. (also known as Diagrams.net) stands out as a preferred choice.

***

### Decision
We will use draw.io to create and manage ERDs.
Key Reasons for Selection:

1. Free and Open-Source: draw.io offers a free, fully functional web-based and desktop application.

2. Ease of Access: Accessible through a browser (web version) or as an offline desktop application.

3. Version Control Friendly: Diagrams are saved as XML files, which can be easily stored in Git or other version control systems.

4. Collaboration Features: Supports diagram sharing via cloud storage services (e.g., Google Drive, OneDrive, Dropbox) for team collaboration.

5. Export Flexibility: Allows exporting diagrams in popular formats, including PNG, PDF, and SVG, which can be embedded in documentation.

6. Customization: Offers extensive libraries, templates, and the ability to customize styles for professional ERDs.


***

### Consequences
Positive:

* Improved Productivity: The intuitive interface enables quick diagram creation and editing.

* Cost Savings: No licensing costs.

* Better Collaboration: Diagrams can be shared and edited in real-time via cloud services.

* Scalable: Can be used for simple projects and large-scale database visualizations.

Negative:

* Dependency on External Tools: Requires cloud storage for collaborative work (e.g., Google Drive). However, draw.io also supports offline collaboration by allowing diagrams to be edited and saved locally via the desktop application, which can serve as a workaround when cloud access is unavailable.

* Learning Curve for Features: While the tool is easy to use, advanced features may require some learning.]

***
### Implementation

<img width="688" alt="601d4a01281e010a02cb570e6a3acf0" src="https://github.com/user-attachments/assets/d8c06557-afdc-4077-8bca-35d934567816" />


***
### References

1. draw.io Web Application: https://app.diagrams.net/

2. User Guide: https://www.diagrams.net/doc/


***
### Revision History
[None]

***
---

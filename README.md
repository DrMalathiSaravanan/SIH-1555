# Smart India Hackathon Workshop
# Date: 24-11-2025
## Register Number: 212223040039
## Name: Dhayananth.P.S

# Problem Title
**SIH 1555:** Create a Virtual Herbal Garden that provides an interactive, educational, and immersive experience to users, showcasing the diverse range of medicinal plants used in AYUSH (Ayurveda, Yoga & Naturopathy, Unani, Siddha, and Homeopathy).

# Problem Description
**Background:** The AYUSH sector relies heavily on medicinal plants and herbs, which form the backbone of traditional healing practices. However, physical gardens are not accessible to everyone. A Virtual Herbal Garden will bridge this gap by offering a digital platform where users can explore, learn, and understand the significance of various medicinal plants from the comfort of their homes.

**Description:** Participants are tasked with developing a Virtual Herbal Garden that is engaging, informative, and user-friendly. This virtual garden should include:
* **Interactive 3D Models:** Realistic 3D models of medicinal plants that users can rotate, zoom, and explore.
* **Detailed Information:** Botanical names, common names, habitat, medicinal uses, and cultivation methods.
* **Multimedia Integration:** High-quality images, videos, and audio descriptions.
* **Search and Filter Options:** Advanced search by medicinal uses, region, and type.
* **Virtual Tours:** Guided tours highlighting specific themes (digestive health, immunity, etc.).
* **User Interaction:** Bookmarking, notes, and social sharing.

# Problem Creator's Organization
Ministry of AYUSH

# Idea
**Project Name: VedaGrove - The Digital Sanctuary**

The proposed solution is a **Web-based 3D Immersive Application (Web3D)** that runs directly in the browser without requiring heavy downloads. It uses "Gamification" to make learning about herbs engaging.

**Key Features:**
1.  **Biomes Navigation:** Plants are categorized into virtual zones (e.g., "The Immunity Grove," "The Digestive Deck").
2.  **X-Ray Vision:** Users can toggle a view to see the roots/rhizomes of the plants under the soil.
3.  **AR Integration:** A "View in My Space" button uses WebXR to project the plant into the user's room via their mobile camera.
4.  **Ayur-Bot:** An AI chatbot that answers questions like "Which plant is good for a headache?"

## Proposed Solution / Architecture Diagram

The application follows a **Client-Server Architecture**. The frontend handles the 3D rendering using the GPU, while the backend serves data and assets.

**Architecture Diagram:**
<img width="3000" height="2000" alt="image" src="https://github.com/user-attachments/assets/85b5b049-ebd1-4649-84a7-41945e72089c" />



# Use Cases
## 1. The AYUSH Student (Education)

Scenario: A student needs to identify the root structure of Ashwagandha.

Action: Uses the "X-Ray View" feature to make the soil transparent and rotate the 3D roots.

Outcome: Gains anatomical knowledge without needing a physical sample.

## 2. The Home Herbalist (Lifestyle)

Scenario: A user wants to find plants that cure insomnia and can grow in a balcony.

Action: Uses the "Filter" tool: Selects 'Insomnia' + 'Potted Plant'.

Outcome: The system highlights the "Brahmi" plant and provides a purchase link or cultivation guide.

## 3. The Tourist/General User (Exploration)

Scenario: A user is curious about Himalayan herbs but cannot travel.

Action: Selects "Virtual Tour: The Himalayan Belt."

Outcome: An audio-guided walkthrough takes them along a virtual path showcasing plants like Shilajit and Rhododendron.

# Technology Stack
## Frontend:

React.js: For the user interface and state management.

Three.js / React Three Fiber: For rendering the 3D interactive environment.

Tailwind CSS: For responsive styling.

## Backend:

Node.js & Express.js: For RESTful API creation.

Python (Optional): For an AI-chatbot feature to answer questions about herbs.

## Database & Storage:

MongoDB: NoSQL database for flexible data storage.

AWS S3 / Cloudinary: For hosting 3D models and video assets.

## Tools:

Blender: For creating and optimizing 3D plant models.

Figma: For UI/UX prototyping.

# Dependencies
1.3D Asset Availability: Access to accurate botanical references to create realistic 3D models of rare plants.

2.WebGL Support: The user's device/browser must support WebGL (standard in most modern smartphones and laptops).

3.Network Bandwidth: High-speed internet is required to stream high-quality 3D textures and audio guides seamlessly.

4.AYUSH Data Validation: Verified medical and botanical data is required from the Ministry of AYUSH to ensure accuracy in descriptions.

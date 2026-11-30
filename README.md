<!-- This is the markdown template for the final project of the Building AI course, 
created by Reaktor Innovations and University of Helsinki. 
Copy the template, paste it to your GitHub README and edit! -->

# Vastu Home

Final project for the Building AI course

## Summary
The objective is to allow anyone to design their dream house by entering plot dimensions, selecting the number of rooms, choosing directions and applying traditional Indian Vastu Shastra principles.
# **Project: Vastu – Design Your Dream Home**

Creating an open-source GitHub project called **VastuHome – Indian Traditional Home Design Assistant**.

The objective is to allow anyone to design their dream house by entering plot dimensions, selecting the number of rooms, choosing directions and applying traditional Indian Vastu Shastra principles.

The project can combine three things:

1. **House planning:** Design a house according to plot dimensions, room requirements and floor plans.
2. **Vastu intelligence:** Suggest room positions, entrances, kitchen, bedrooms, toilets, water sources and other features according to traditional Vastu principles.
3. **Interactive visualization:** Display a 2D house layout 

Conceptual visual references for the proposed project.

## **1. Proposed GitHub project structure**

# 🏡 VastuHome – Indian Traditional Vastu House Planner

**Design Your Dream Home with Indian Traditional Vastu Principles**

VastuHome is an open-source project designed to help people plan and visualize their dream houses using traditional Indian Vastu Shastra principles combined with modern architectural design.

The application will allow users to enter their plot dimensions, choose their preferred house configuration, arrange rooms and receive Vastu-based suggestions.

## 🎯 Project Objectives

- Design houses according to plot dimensions.
- Apply traditional Indian Vastu Shastra principles.
- Recommend suitable room positions and directions.
- Support different house configurations and floor plans.
- Generate interactive 2D floor plans.
- Explore 3D house visualization.
- Provide explanations and references for every Vastu recommendation.
- Consider regional Indian architectural traditions.

## ✨ Planned Features

### 1. Plot Configuration

- Plot length and width.
- North direction and plot orientation.
- Road location and entrance.
- Plot shape and available area.

### 2. Room Configuration

- Living room
- Master bedroom
- Children's bedroom
- Kitchen
- Prayer room (Puja Ghar)
- Bathroom and toilet
- Dining room
- Staircase
- Parking and garden

### 3. Vastu Recommendation Engine

- Vastu Purusha Mandala.
- Eight directions and their traditional associations.
- Room placement recommendations.
- Main entrance suggestions.
- Kitchen and bedroom placement.
- Water source and staircase placement.

### 4. House Visualization

- Interactive 2D floor-plan designer.
- Room resizing and positioning.
- Doors and windows.
- Furniture placement.
- Future 3D visualization.

## 🛠️ Technology Stack

- Frontend: React.js
- Backend: Python / FastAPI
- Drawing: Konva.js
- Database: PostgreSQL
- Rule Engine: Python + JSON
- Visualization: SVG, Canvas and Three.js

## 📚 Data Sources and References

The project will use historical architectural literature, publicly available research and verified architectural references.

Primary references:

1. Brihat Samhita – Varahamihira.
2. Mayamata – Traditional Indian architecture.
3. Manasara – Indian architectural science.
4. Samarangana Sutradhara – King Bhoja.
5. Aparajitaprccha – Western Indian architectural traditions.

Additional resources:

- IGNCA: [https://ignca.gov.in/](https://ignca.gov.in/)
- Wisdom Library: [https://www.wisdomlib.org/](https://www.wisdomlib.org/)
- OpenStreetMap: [https://www.openstreetmap.org/](https://www.openstreetmap.org/)
- GOBS India: [https://gobs.aeee.in/](https://gobs.aeee.in/)

All extracted Vastu rules should retain their original source, chapter or verse where available, regional tradition and verification status.

## 📁 Project Structure

```
vastu-home-planner/
├── README.md
├── data/
│   ├── vastu_rules.json
│   ├── directions.json
│   └── room_preferences.json
├── src/
│   ├── app.py
│   ├── vastu_engine.py
│   ├── house_planner.py
│   └── floor_plan.py
├── frontend/
├── assets/
├── tests/
└── docs/
```

## 🚀 Development Roadmap

- Collect traditional Vastu literature.
- Build a structured Vastu knowledge database.
- Develop the Vastu recommendation engine.
- Create plot configuration functionality.
- Develop an interactive 2D floor-plan designer.
- Integrate room placement recommendations.
- Add 3D house visualization.
- Support multiple Indian architectural traditions.
- Test and validate recommendations.

## 🤝 Contributions

Developers, architects, researchers, Sanskrit scholars and Vastu experts are welcome to contribute.

We encourage contributions in:

- Traditional architectural research.
- Vastu knowledge and data collection.
- Software development.
- UI/UX design.
- 2D and 3D visualization.

## ⚠️ Disclaimer

This project presents traditional Vastu principles for educational and design exploration. Vastu recommendations are not scientific guarantees. They should not replace structural engineering, building codes, local regulations, climate considerations or professional architectural advice.

## 📜 License

MIT License (subject to the licensing terms of incorporated datasets and third-party resources).

---

**Let's combine Indian architectural heritage with modern technology to design better homes.**

## **7. Where will your project code be available?**

There are two different things:

- **Existing source code:** The repositories linked in Section 4 are already available on GitHub.
- **Your VastuHome code:** This is a proposed new project. It does not yet have a published GitHub repository.


Repository name: `vastu-home-planner`

Choose Public if you want the community to contribute.

## **8. My additional suggestions for making this project special**

I would add five advanced features over time:

1. **Vastu Compass:** Automatically divide the plot into eight directions and the centre, using its actual orientation.
2. **Automatic House Designer:** User enters plot dimensions, number of bedrooms and other requirements; the application generates alternative floor plans.
3. **Vastu Score:** Evaluate each design against selected traditional rules and explain the score rather than presenting it as an absolute measure.
4. **Regional Vastu:** Allow users to select Gujarati, Rajasthani, South Indian and other architectural traditions.
5. **AI House Assistant:** Users describe their dream home in natural language, and the system converts their requirements into a proposed layout.


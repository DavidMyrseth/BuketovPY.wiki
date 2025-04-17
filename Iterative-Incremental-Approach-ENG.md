🎯 Lesson Objective

The goal is to explore different software development methodologies: the Iterative Model, the Incremental Model, and the Waterfall Model.
🧠 Theoretical Part
Iterative Model



The Iterative Model is a software development approach that involves repeating development cycles. A project is divided into smaller parts, each of which is improved and refined through multiple iterations.

Example:
Imagine building a house by starting with a small model. With each iteration, the model is enhanced with new details and improvements.

Iterative Model
🔸 When to Use the Iterative Model

    Requirements are clearly defined and understandable.

    The software application is large-scale.

    Changes are expected in the future.

✅ Advantages of the Iterative Model

    Easier testing and debugging due to smaller iterations.

    Supports parallel development.

    Adapts well to changing requirements.

    Risks are identified and resolved early.

    Less time spent on documentation, more on design.

    Early feedback and continuous improvement.

    Early detection of issues and risk reduction.

🧪 Task: Build a "Mini Calculator" Using the Iterative Approach
Iteration 1 – Simple Addition

    Program asks for two numbers and returns their sum.

    Displays the result to the user.

⏱️ Time: 10–15 min
📋 Manual Testing:

    2 + 3 → 5

    1 + 4 → 5

    0 + 0 → 0

Iteration 2 – More Operations

    Add subtraction, multiplication, and division.

    Create a selection menu:

        Add

        Subtract

        Multiply

        Divide

⏱️ Time: 10–15 min
📋 Testing:

    Try each operation with different values.

    Include both integers and floating-point numbers.

Iteration 3 – Input Validation

    Ensure the user enters numbers.

    Prevent division by zero.

⏱️ Time: 10–15 min
📋 Testing:

    Enter a letter or empty input → program shouldn't crash.

    Try dividing by zero → program should show an error message.

Iteration 4 – Logical Enhancements

    Add feature: "Show previous result" or a history list of all calculations.

⏱️ Time: 10–15 min
📋 Testing:

    Perform multiple calculations → verify history is correct.

    Re-test all operations for stability.

🧱 Incremental Process Model

The Incremental Model starts with a basic system built with core functionality and delivered to the client. Additional features are developed and delivered in subsequent versions.

Incremental Model
🔄 Phases of the Incremental Model

    Requirement Analysis: Plan only for the next version, enabling flexibility.

    Design & Development: Start with independent core functions, then build on them.

    Deployment & Testing: Deliver and test each version incrementally.

    Final Implementation: The final version is fully deployed to the client.

Example: Building a house step by step: foundation, walls, roof, interior...
🧩 Types of Incremental Models

    Staged Delivery Model: Each part of the project is delivered separately.

Staged Delivery

    Parallel Development Model: Subsystems are developed simultaneously to reduce time-to-market (TTM).

Parallel Development
✅ When to Use the Incremental Model

    Early product delivery is needed.

    Project includes risks or new technology.

    Requirements are mostly known beforehand.

    Effective for long development cycles.

✅ Advantages

    Faster delivery.

    Clear progress for the client.

    Easier to implement changes.

    Risk management via early testing.

    Flexible and cost-effective scope adjustments.

❌ Disadvantages

    Requires skilled team and planning.

    May lead to higher overall cost.

    Poor initial requirement definition may affect system design.

    Fixes in one part might affect others.

🏥 Practical Task – Hospital Patient Management System (Incremental Model)
🎯 Goal:

Apply the Incremental Process Model to build a step-by-step console application to manage hospital data.
🔄 Increment 1 – Manage Patients

    Add patients (name, age)

    View patient list
    📌 Data stored in a simple list.

🔄 Increment 2 – Manage Doctors

    Add doctors (name, specialty)

    View doctor list

🔄 Increment 3 – Manage Appointments

    Create appointment (link patient & doctor)

    View appointments

🔄 Increment 4 (Optional) – Export Functionality

    Save data to a .txt file.

    Load data from file.

💧 Waterfall Method

The Waterfall Model is a traditional linear software development process. Each phase is completed before moving to the next: requirements → design → development → testing → deployment.

Waterfall Model
🔸 Stages of the Waterfall Model

    Requirements: Define project goals, scope, resources, and schedule.

    Design: Plan system architecture and tasks.

    Implementation: Develop based on design.

    Verification: Test the software.

    Maintenance: Fix issues and update after release.

✅ Benefits of Waterfall

    Clear project structure.

    Fixed costs and timeline.

    Easy progress tracking (e.g., Gantt charts).

    Ideal for repetitive, similar projects.

    Strong documentation and historical tracking.

    Better risk mitigation during planning.

    Defined roles and responsibilities.

    Suitable for less experienced teams.

    Less scope creep due to fixed requirements.

❌ Limitations of Waterfall

    Longer delivery time.

    Limited flexibility for innovation.

    Less opportunity for client feedback mid-process.

    Higher chance of post-launch changes.

    Delay if one phase encounters issues.

🏠 Development Models as Construction Metaphors
Waterfall Approach (Sequential Building)

    Requirements: Define size, rooms, materials.

    Design: Create blueprints.

    Construction: Build as per design.

    Inspection: Ensure compliance.

    Handover: Deliver the finished house.

Iterative Model (Cyclical Building)

    Plan & Prototype: Build a rough model.

    Iteration 1: Foundation and frame → inspection.

    Iteration 2: Interior finishes, doors/windows → inspection and feedback.

    Iteration 3: Final finishes and landscaping → final inspection.

Incremental Model (Layered Building)

    Increment 1: Foundation and frame.

    Increment 2: Roof, walls, plumbing.

    Increment 3: Electrical, interior design.

    Final Increment: Landscaping, final polish.
# decision-tree-assignment
Deterministic Decision Tree for Daily Reflection using structured JSON logic
# Deterministic Decision Tree – Write-up

## 1. Why I chose these specific questions

The questions were selected to reflect key aspects of a person’s daily decision-making process: emotional state, priorities, productivity, mindset, and habits. These dimensions were chosen because they directly influence both short-term actions and long-term behavior.

The emotional state question helps identify the user’s mental condition, which impacts focus and performance. Priority and deadline-related questions ensure that urgent tasks are addressed first. Productivity-based questions evaluate how effectively time is being used, while mindset questions capture the user’s internal attitude. Finally, habit-related questions assess consistency and discipline, which are critical for long-term improvement.

Overall, these questions create a balanced system that captures both internal (thoughts, emotions) and external (actions, tasks) factors.

---

## 2. How I designed the branching and trade-offs

The decision tree follows a deterministic structure, where each input leads to a predefined next node. This ensures consistency and eliminates randomness.

Each question node contains fixed options, which lead to decision nodes that evaluate the response. These decision nodes then connect to reflection nodes that provide feedback. Bridge nodes are used to connect different sections (axes), maintaining a structured flow from one stage to another.

### Trade-offs:

* Simplicity vs Depth:
  I chose a simpler structure with clear options instead of adding too many conditions, to maintain readability and usability.

* Determinism vs Personalization:
  The system avoids vague or subjective inputs to ensure consistent outputs, even though this limits personalization.

* Fixed Flow vs Flexibility:
  The tree follows a fixed sequence (emotion → productivity → mindset → habits), which makes it easier to design and debug, but less dynamic.

---

## 3. Psychological sources that informed the design

The design is influenced by basic psychological principles:

* Cognitive Behavioral Theory (CBT):
  The connection between thoughts, emotions, and actions is reflected in the structure of the tree.

* Self-reflection theory:
  The use of structured questions encourages users to think about their behavior and decisions.

* Habit formation concepts:
  The inclusion of routine-based questions emphasizes consistency and gradual improvement.

* Motivation theory:
  By evaluating urgency, productivity, and mindset, the system encourages goal-oriented behavior.

These principles ensure that the tree is not only logical but also meaningful from a behavioral perspective.

---

## 4. What I would improve with more time

With more time, I would enhance the system in the following ways:

* Add personalization based on user history and past responses
* Introduce a weighted scoring system for better decision accuracy
* Build an interactive AI agent using this tree as a base
* Develop a visual interface for better user experience
* Track user data over time to provide progress insights

---

## Conclusion

This deterministic decision tree provides a structured approach to reflection and decision-making. By combining multiple behavioral factors into a clear and logical flow, the system ensures consistent outputs while remaining simple and effective.

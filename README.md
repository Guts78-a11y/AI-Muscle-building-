# AI-Muscle-building-
# This is a simple Flask web app for an AI Muscle Building App.
# It generates personalized workout plans based on user inputs like fitness level, goals, and available equipment.
# The "AI" part is a rule-based system that suggests plans. For real AI, you could integrate with APIs like OpenAI for more advanced suggestions.
# To run: Install Flask (pip install flask), then run this file and visit http://127.0.0.1:5000/ in your browser.

from flask import Flask, render_template, request
import random  # For some randomness in plans to simulate AI variation

app = Flask(__name__)

# Sample workout database (expand this for more variety)
WORKOUTS = {
    'beginner': {
        'upper_body': ['Push-ups: 3 sets of 10', 'Dumbbell Rows: 3 sets of 12', 'Shoulder Press: 3 sets of 10'],
        'lower_body': ['Squats: 3 sets of 12', 'Lunges: 3 sets of 10 per leg', 'Calf Raises: 3 sets of 15'],
        'full_body': ['Burpees: 3 sets of 8', 'Plank: 3 sets of 30 seconds', 'Jumping Jacks: 3 sets of 20']
    },
    'intermediate': {
        'upper_body': ['Bench Press: 4 sets of 8', 'Pull-ups: 4 sets of 6', 'Overhead Press: 4 sets of 8'],
        'lower_body': ['Deadlifts: 4 sets of 6', 'Leg Press: 4 sets of 10', 'Hamstring Curls: 4 sets of 12'],
        'full_body': ['Clean and Jerk: 4 sets of 5', 'Mountain Climbers: 4 sets of 20', 'Kettlebell Swings: 4 sets of 15']
    },
    'advanced': {
        'upper_body': ['Weighted Dips: 5 sets of 5', 'Chin-ups: 5 sets of 8', 'Arnold Press: 5 sets of 6'],
        'lower_body': ['Front Squats: 5 sets of 5', 'Romanian Deadlifts: 5 sets of 8', 'Pistol Squats: 5 sets of 5 per leg'],
        'full_body': ['Snatch: 5 sets of 3', 'Turkish Get-ups: 5 sets of 4', 'Battle Ropes: 5 sets of 30 seconds']
    }
}

# Function to generate a plan (simple "AI" logic)
def generate_plan(level, goal, equipment):
    if goal == 'build_muscle':
        focus = random.choice(['upper_body', 'lower_body', 'full_body'])
    elif goal == 'lose_fat':
        focus = 'full_body'  # More cardio-oriented
    else:
        focus = 'upper_body'  # Default

    base_plan = WORKOUTS.get(level, {}).get(focus, [])
    
    # Adjust for equipment
    if equipment == 'none':
        base_plan = [ex for ex in base_plan if 'Dumbbell' not in ex and 'Press' not in ex]  # Filter out equipment needs
    
    # Add randomness for "AI" feel
    random.shuffle(base_plan)
    
    # Add nutrition tip (simulated AI)
    nutrition_tip = random.choice([
        "Consume 1.6-2.2g of protein per kg of body weight daily.",
        "Stay hydrated and aim for 7-9 hours of sleep.",
        "Incorporate veggies and whole grains for balanced nutrition."
    ])
    
    return base_plan, nutrition_tip

@app.route('/', methods=['GET', 'POST'])
def home():
    if request.method == 'POST':
        level = request.form['level']
        goal = request.form['goal']
        equipment = request.form['equipment']
        plan, tip = generate_plan(level, goal, equipment)
        return render_template('index.html', plan=plan, tip=tip)
    
    return render_template('index.html', plan=None, tip=None)

# HTML template (save this as templates/index.html)
HTML_TEMPLATE = """
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>AI Muscle Building App</title>
    <style>
        body { font-family: Arial, sans-serif; max-width: 800px; margin: auto; padding: 20px; }
        form { margin-bottom: 20px; }
        label { display: block; margin: 10px 0; }
        button { padding: 10px; background: #4CAF50; color: white; border: none; cursor: pointer; }
        ul { list-style-type: none; padding: 0; }
        li { background: #f0f0f0; margin: 5px 0; padding: 10px; }
    </style>
</head>
<body>
    <h1>AI Muscle Building App</h1>
    <p>Enter your details for a personalized workout plan!</p>
    <form method="POST">
        <label>Fitness Level:
            <select name="level">
                <option value="beginner">Beginner</option>
                <option value="intermediate">Intermediate</option>
                <option value="advanced">Advanced</option>
            </select>
        </label>
        <label>Goal:
            <select name="goal">
                <option value="build_muscle">Build Muscle</option>
                <option value="lose_fat">Lose Fat</option>
                <option value="maintain">Maintain</option>
            </select>
        </label>
        <label>Equipment:
            <select name="equipment">
                <option value="gym">Gym Access</option>
                <option value="home">Home Weights</option>
                <option value="none">Bodyweight Only</option>
            </select>
        </label>
        <button type="submit">Generate Plan</button>
    </form>
    {% if plan %}
        <h2>Your Personalized Plan:</h2>
        <ul>
            {% for exercise in plan %}
                <li>{{ exercise }}</li>
            {% endfor %}
        </ul>
        <h3>Nutrition Tip:</h3>
        <p>{{ tip }}</p>
    {% endif %}
</body>
</html>
"""

# To save the template file automatically (in code, but in practice, create 'templates' folder and save index.html)
if __name__ == '__main__':
    import os
    os.makedirs('templates', exist_ok=True)
    with open('templates/index.html', 'w') as f:
        f.write(HTML_TEMPLATE)
    app.run(debug=True)

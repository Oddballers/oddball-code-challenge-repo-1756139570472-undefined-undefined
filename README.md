# oddball-code-challenge-repo-1756139570472-undefined-undefined

# Coding Challenge

## Problem Description
Hello undefined! Welcome to your coding challenge for the Full Stack Engineer position at Wilcore. In this challenge, you will be creating a simple form application using React and a Ruby on Rails backend. Your task is to build a user-friendly form that captures user data, validates the input, and submits it to the backend API. You will also need to ensure that the application adheres to accessibility standards and is optimized for performance.

The form will include the following fields:
- Name (text input)
- Email (text input)
- Age (number input)
- Comments (textarea)

The front-end will be built using React, and the back-end will be a Ruby on Rails API that handles form submissions. You will be provided with starter code files that contain some intentional bugs to challenge your debugging skills.

## Requirements
1. Build a form using React that captures user input.
2. Validate the form inputs to ensure:
   - Name is not empty.
   - Email is valid.
   - Age is a positive number.
3. On form submission, send the data to a Ruby on Rails backend.
4. Implement error handling for the API response.
5. Ensure the application is compliant with WCAG accessibility standards.
6. Write unit tests for your components and API interactions.

## Technical Specifications
- **Front-end**: React
- **Back-end**: Ruby on Rails
- **Database**: SQLite (Rails default)
- **Testing**: Jest for React, RSpec for Rails
- **Accessibility**: Follow WCAG 2.1 guidelines

### Starter Code Files

1. **Frontend (React)** - `Form.js`
```javascript
import React, { useState } from 'react';

const Form = () => {
    const [name, setName] = useState('');
    const [email, setEmail] = useState('');
    const [age, setAge] = useState('');
    const [comments, setComments] = useState('');
    const [error, setError] = useState('');

    const handleSubmit = async (e) => {
        e.preventDefault();
        if (!name || !email.includes('@') || age <= 0) {
            setError('Please fill in all fields correctly.');
            return;
        }

        const formData = { name, email, age, comments };

        try {
            const response = await fetch('http://localhost:3000/api/forms', {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify(formData),
            });

            if (!response.ok) {
                throw new Error('Network response was not ok');
            }

            // Clear form upon successful submission
            setName('');
            setEmail('');
            setAge('');
            setComments('');
            setError('');
        } catch (error) {
            setError('Failed to submit the form');
        }
    };

    return (
        <form onSubmit={handleSubmit}>
            <label>
                Name:
                <input type="text" value={name} onChange={(e) => setName(e.target.value)} required />
            </label>
            <label>
                Email:
                <input type="text" value={email} onChange={(e) => setEmail(e.target.value)} required />
            </label>
            <label>
                Age:
                <input type="number" value={age} onChange={(e) => setAge(e.target.value)} required />
            </label>
            <label>
                Comments:
                <textarea value={comments} onChange={(e) => setComments(e.target.value)} />
            </label>
            <button type="submit">Submit</button>
            {error && <p>{error}</p>}
        </form>
    );
};

export default Form;
```

2. **Backend (Ruby on Rails)** - `forms_controller.rb`
```ruby
class FormsController < ApplicationController
  def create
    @form = Form.new(form_params)
    if @form.save
      render json: @form, status: :created
    else
      render json: @form.errors, status: :unprocessable_entity
    end
  end

  private

  def form_params
    params.require(:form).permit(:name, :email, :age, :comments)
  end
end
```

3. **Model (Ruby on Rails)** - `form.rb`
```ruby
class Form < ApplicationRecord
  validates :name, presence: true
  validates :email, presence: true
  validates :age, numericality: { only_integer: true, greater_than: 0 }
end
```

## Evaluation Criteria
- Correctness: Does the form validate inputs and handle submissions correctly?
- Code Quality: Is the code clean, readable, and well-organized?
- Accessibility: Does the application follow accessibility best practices?
- Testing: Are there unit tests for critical components and API interactions?
- Debugging: Were you able to identify and fix the bugs in the starter code?

## Submission Instructions
1. Fork the repository containing this challenge.
2. Implement the form as per the requirements.
3. Ensure all tests pass.
4. Push your changes and submit a pull request for review.
5. Include a README file explaining your approach and any assumptions made.

Good luck, and we look forward to reviewing your submission!
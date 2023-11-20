# Testing
![](https://programmerhumor.io/wp-content/uploads/2023/04/programmerhumor-io-testing-memes-programming-memes-5b1a553e6c791f7.jpg)
## Important links
- [React Testing Library Documentation](https://testing-library.com/docs/react-testing-library/intro)
- [Queries - React Testing Library](https://testing-library.com/docs/queries/about/)
- [waitFor - React Testing Library](https://testing-library.com/docs/dom-testing-library/api-async#waitfor)
- [userEvent - React Testing Library](https://testing-library.com/docs/user-event/intro)

To be honest I am lazy to write tests... And because of this:
- [Your best friend to generate tests](https://chat.openai.com)
- [Your second best friend to generate tests](https://github.com/features/copilot)

Always check what those friends generate for you. Every time you need to edit it a little bit.
## Motivation
### Why should you test your code in my opinion?
- Does it do what is expected by a task?
- Is it well structured?
- Didn't I break it with my edits?
### When should you write tests?
- Best case: During or immediately after implementation of a component/utility.
- Okay case: After a while when your project manager gives you capacity for that.
- Worst case: We don't have the time or money to test.
### Benefits of testing
- Reliability: Testing catches bugs early, ensuring stable and dependable components.
- Confidence: Tests provide assurance when making changes, reducing the fear of breaking existing functionality.
- Code Quality: Testable code tends to be cleaner, modular, and easier to maintain.
- Documentation: Tests act as a form of documentation, clarifying expected behavior.
- Cost Efficiency: Early bug detection saves resources by minimizing fixes later in development.
- Speed and Adaptability: Testing accelerates development and ensures seamless scalability.
Testing isn't just about catching bugs; it's about building confidence, improving code quality, and creating reliable, scalable applications.
## Types
### 1. Unit Tests
- Purpose: Test individual components or functions in isolation.
- Focus: Verify that each unit of code works as expected.
- Implementation: Test individual React components or utility functions without reliance on external resources or dependencies.
#### Technologies
- `jest`
  - Popular JavaScript framework primarily used for testing JavaScript code.
  - It provides a comprehensive suite for writing, running, and managing tests.
  - Offers features like built-in assertion libraries, mocking capabilities, parallel test execution, and code coverage reports.
- `@testing-library/react`
  - Is a testing utility focused on helping developers write tests.
  - Offers a set of functions to query and interact with rendered components.
- `jest-mock`
  - Is a feature within the Jest testing framework that allows developers to create mock versions of functions, modules, or objects during testing.
  - These mocks simulate the behavior of real code elements, enabling isolated testing and eliminating dependencies on external resources or complex functionalities.
  - Mocks help in creating predictable and controlled testing scenarios, enabling thorough testing without relying on the actual implementation of certain functionalities or components.

#### Setup

Install devDependencies:
```
npm install --save-dev jest jest-mock @types/jest @types/node @testing-library/react @testing-library/user @testing-library/jest-dom ts-jest jest-environment-jsdom
```
Run test init script
```
npx ts-jest config:init
```
Make sure that your `jest.config.ts` file looks like this:
```
const nextJest = require('next/jest');

const createJestConfig = nextJest({
	// Provide the path to your Next.js app to load next.config.js and .env files in your test environment
	dir: './'
});

// Add any custom config to be passed to Jest
/** @type {import('jest').Config} */
const config = {
	setupFilesAfterEnv: ['<rootDir>/jest.setup.js'],
	testEnvironment: 'jest-environment-jsdom',
	preset: 'ts-jest',
	verbose: true,
  collectCoverageFrom: ['<rootDir>/src/**/*.ts?(x)'],
  coverageReporters: ['text-summary', 'html', 'cobertura'],
};

// createJestConfig is exported this way to ensure that next/jest can load the Next.js config which is async
module.exports = createJestConfig(config);
```
Add `setup.ts` to `tests` folder containing this:
```
import '@testing-library/jest-dom';
```

#### Example of component:
```tsx
import React, { FC } from 'react';

interface ButtonGroupProps {
  showPrimary: boolean;
  showSecondary: boolean;
  showTertiary: boolean;
}

const ButtonGroup: FC<ButtonGroupProps> = ({
  showPrimary,
  showSecondary,
  showTertiary,
}) => {
  return (
    <div>
      {showPrimary && <button data-testid="primary-button">Primary Button</button>}
      {showSecondary && <button data-testid="secondary-button">Secondary Button</button>}
      {showTertiary && <button data-testid="tertiary-button">Tertiary Button</button>}
    </div>
  );
};
```
Example of tests:
```tsx
// ButtonGroup.test.tsx
import React from 'react';
import { render } from '@testing-library/react';
import ButtonGroup from './ButtonGroup';

describe('ButtonGroup component', () => {
  it('should render only the primary button', () => {
    const { getByTestId, queryByTestId } = render(
      <ButtonGroup showPrimary={true} showSecondary={false} showTertiary={false} />
    );

    expect(getByTestId('primary-button')).toBeInTheDocument();
    expect(queryByTestId('secondary-button')).not.toBeInTheDocument();
    expect(queryByTestId('tertiary-button')).not.toBeInTheDocument();
  });

  it('should render only the secondary button', () => {
    const { getByTestId, queryByTestId } = render(
      <ButtonGroup showPrimary={false} showSecondary={true} showTertiary={false} />
    );

    expect(queryByTestId('primary-button')).not.toBeInTheDocument();
    expect(getByTestId('secondary-button')).toBeInTheDocument();
    expect(queryByTestId('tertiary-button')).not.toBeInTheDocument();
  });

  it('should render only the tertiary button', () => {
    const { getByTestId, queryByTestId } = render(
      <ButtonGroup showPrimary={false} showSecondary={false} showTertiary={true} />
    );

    expect(queryByTestId('primary-button')).not.toBeInTheDocument();
    expect(queryByTestId('secondary-button')).not.toBeInTheDocument();
    expect(getByTestId('tertiary-button')).toBeInTheDocument();
  });
});
```

#### Queries
Are returned by `render` function. **We have 6 types of queries**:

-- | No Match | 1 Match | 1+ Match | Await?
-- | -- | -- | -- | --
getBy... | throw | return | throw | No
findBy... | throw | return | throw | Yes
queryBy... | null | return | throw | No
getAllBy... | throw | array | array | No
findAllBy... | throw | array | array | Yes
queryAllBy... | [] | array | array | No

`getBy`
- Use getBy queries when you expect a single element to match the query criteria. It throws an error if no matching element is found or if more than one element is found.

```tsx
it('should test something', () => {
  const { getByTestId } = render(...)
  ...
  expect(getByTestId('some-testing-id')).toBeInTheDocument();
  ...
});
```

`findBy`
- Use findBy queries when you're dealing with asynchronous actions, such as fetching data or delayed rendering. It returns a promise that resolves when the element matching the query is found or times out.

```tsx
it('should test something', async () => {
  const { findByText } = render(...);
  ...
  const elementWithText = await findByText('Your Text');
  expect(elementWithText).toBeInTheDocument();
  ...
});
```

`queryBy`
- Use queryBy queries when you expect to find either one matching element or none at all. It returns null if no element is found, making it suitable for optional elements.

```tsx
it('should test something', () => {
  const { queryByAltText } = render(...);
  ...
  expect(queryByAltText('Alt Text')).not.toBeInTheDocument();
  ...
});
```

`getAllBy`
- Use getAllBy queries when you expect multiple elements to match the query criteria. It throws an error if no elements are found that match the query.

```tsx
it('should test something', () => {
  const { getAllByTestId } = render(...)
  ...
  expect(getAllByTestId('some-testing-id')).toHaveLength(2);
  ...
});
```

`findAllBy`
- Use findAllBy queries when handling asynchronous scenarios where you expect multiple elements to match the query criteria. It returns a promise that resolves to an array of elements once they are found or times out.

```tsx
it('should test something', async () => {
  const { findAllByTitle } = render(...);
  ...
  const elementsByTitle = await findAllByTitle('Some Title');
  expect(elementsByTitle).toHaveLength(2);
  ...
});
```

`queryAllBy`
- Use queryAllBy queries when you expect to find zero or more elements that match the query criteria. It returns an empty array if no elements are found, making it suitable for optional or multiple elements.

```tsx
it('should test something', () => {
  const { queryAllByLabelText } = render(...);
  ...
  const elementsByLabelText = queryAllByLabelText('Some Label');
  expect(elementsByLabelText).toHaveLength(2);
  ...
});
```

**Each type can have following sufixes**:

`ByLabelText`
- find by label or aria-label text content (getByLabelText, queryByLabelText, getAllByLabelText, queryAllByLabelText, findByLabelText, findAllByLabelText)

```tsx
it('should test something', () => {
  const { getByLabelText } = render(...);
  ...
  const elementByLabelText = getByLabelText('Label Text');
  expect(elementByLabelText).toBeInTheDocument();
  ...
});
```

`ByPlaceholderText`
- find by input placeholder value (getByPlaceholderText, queryByPlaceholderText, getAllByPlaceholderText, queryAllByPlaceholderText, findByPlaceholderText, findAllByPlaceholderText)

```tsx
it('should test something', () => {
  const { getByPlaceholderText } = render(...);
  ...
  const elementByPlaceholderText = getByPlaceholderText('Placeholder Text');
  expect(elementByPlaceholderText).toBeInTheDocument();
  ...
});
```

`ByText`
- find by element text content (getByText, queryByText, getAllByText, queryAllByText, findByText, findAllByText)

```tsx
it('should test something', () => {
  const { getByText } = render(...);
  ...
  const elementByText = getByText('Element Text');
  expect(elementByText).toBeInTheDocument();
  ...
});
```

`ByDisplayValue`
- find by form element current value (getByDisplayValue, queryByDisplayValue, getAllByDisplayValue, queryAllByDisplayValue, findByDisplayValue, findAllByDisplayValue)

```tsx
it('should test something', () => {
  const { getByDisplayValue } = render(...);
  ...
  const elementByDisplayValue = getByDisplayValue('Displayed Value');
  expect(elementByDisplayValue).toBeInTheDocument();
  ...
});
```

`ByAltText`
- find by img alt attribute (getByAltText, queryByAltText, getAllByAltText, queryAllByAltText, findByAltText, findAllByAltText)

```tsx
it('should test something', () => {
  const { getByAltText } = render(...);
  ...
  const elementByAltText = getByAltText('Alt Text');
  expect(elementByAltText).toBeInTheDocument();
  ...
});
```

`ByTitle`
- find by title attribute or SVG title tag (getByTitle, queryByTitle, getAllByTitle, queryAllByTitle, findByTitle, findAllByTitle)

```tsx
it('should test something', () => {
  const { getByTitle } = render(...);
  ...
  const elementByTitle = getByTitle('Title Text');
  expect(elementByTitle).toBeInTheDocument();
  ...
});
```

`ByRole`
- find by ARIA role (getByRole, queryByRole, getAllByRole, queryAllByRole, findByRole, findAllByRole)

```tsx
it('should test something', () => {
  const { getByRole } = render(...);
  ...
  const elementByRole = getByRole('button');
  expect(elementByRole).toBeInTheDocument();
  ...
});
```

`ByTestId`
- find by data-testid attribute (getByTestId, queryByTestId, getAllByTestId, queryAllByTestId, findByTestId, findAllByTestId)

```tsx
it('should test something', () => {
  const { getByTestId } = render(...);
  ...
  const elementByTestId = getByTestId('some-testing-id');
  expect(elementByTestId).toBeInTheDocument();
  ...
});
```
#### Mocking
Jest provides powerful mocking capabilities to simulate or replace functionality during testing. Here's an overview of Jest mocking:

**Mocking a prop of a component**
- When you want to test that some function has been called.
```tsx
// Component.tsx
const Component = ({ buttonText, onClick}: ComponentProps) => (
  <button onClick={onClick}>{buttonText}</button>
);
// Component.test.tsx
const onClickMock = jest.fn();

describe('<Component />', () => {
  it('should call onClick on button click', async () => {
    const user = userEvent.setup();
    const { getByText } = render(<Component buttonText="someText" onClick={onClickMock} />);
    await user.click(getByText('someText'));
    await waitFor(() => expect(onClickMock).toHaveBeenCalledTimes(1));
  });
});
```

**Mocking an external function/hook**
- When you want to test that some function/hook has been called.

```tsx
// Component.tsx
import { login } from '@/utils/login';

const Component = ({ buttonText }: ComponentProps) => (
  <button onClick={login}>{buttonText}</button>
);
// Component.test.tsx
import { mocked } from 'jest-mock';

import { login } from '@/utils/login';

jest.mock('@/utils/login');
const loginMock = mocked(login);

describe('<Component />', () => {
  it('should call onClick on button click', async () => {
    const user = userEvent.setup();
    const { getByText } = render(<Component buttonText="someText" />);
    await user.click(getByText('someText'));
    await waitFor(() => expect(loginMock).toHaveBeenCalledTimes(1));
  });
});
```

- When you want to mock return data of a function/hook

```tsx
// Component.tsx
import { useUserData } from '@/hooks/useUserData';

const Component = () => {
  const { name } = useUserData();

  return (
    <div>{name}</div>
  );
};
// Component.test.tsx
import { mocked } from 'jest-mock';

import { useUserData } from '@/hooks/useUserData';

jest.mock('@/hooks/useUserData');
const useUserDataMock = mocked(useUserData);

describe('<Component />', () => {
  it('should display correct name', () => {
    useUserData.mockReturnValue({ name: 'someName' });
    const { getByText } = render(<Component />);
    expect(getByText('someName')).toBeInTheDocument();
  });
});
```

#### Actions before and after a test or tests

`beforeAll`, `afterAll`, `beforeEach`, and `afterEach` are Jest's built-in functions used to set up and tear down test environments or perform specific actions before or after tests. They help in maintaining clean and predictable test setups.

- `beforeAll`: Runs once before all tests in a test suite.
- `afterAll`: Runs once after all tests in a test suite.

```tsx
describe('Scoped test suite with beforeAll and afterAll', () => {
  jest.mock('@hooks/useData');
  const useDataMock = mocked('@hooks/useData');

  beforeAll(() => {
    useDataMock.mockReturnValue({ name: 'someName' });
  });

  afterAll(() => {
    jest.unmock('@hooks/useData');
  });

  it('Test 1', () => {
    // Test component that uses useData hook
  });
});
```

- `beforeEach`: Runs before each test in a test suite.
- `afterEach`: Runs after each test in a test suite.

```tsx
describe('Scoped test suite with beforeEach and afterEach', () => {
  let counter = 0;

  beforeEach(() => {
    counter += 1;
  });

  afterEach(() => {
    counter = 0; // Reset the counter after each test
  });

  it('Test 1', () => {
    expect(counter).toBe(1);
  });

  it('Test 2', () => {
    expect(counter).toBe(1);
  });
});
```

### 2. Snapshot Tests
- Purpose: Capture the visual representation of a component or UI.
- Focus: Ensure that UI components don't unexpectedly change their appearance.
- Implementation: Take snapshots (HTML + CSS) of the rendered component and compare them to previously stored snapshots to detect unintended changes.
#### Technologies
- `jest`
- `@testing-library/react`
#### Setup
- Install dependencies and setup jest config as in Unit tests.
#### Example
Following code will store snapshost in a folder `__snapshots__`:
```tsx
it('should test something', () => {
  const { asFragment } = render(...);
  ...
  expect(asFragment()).toMatchSnapshot();
  ...
});
```
### 3. Async Tests
- Purpose: Test asynchronous behavior such as API calls, state updates or user interactions (clicking, typing...).
- Focus: Verify the correctness of code that depends on asynchronous operations.
- Implementation: Use techniques like mocking or async/await to handle asynchronous behavior in tests.
#### Technologies
- `jest`
- `@testing-library/react`
- `@testing-library/user-event`
  - Is an extension of `@testing-library/react` that provides simulated user interactions, such as typing, clicking, and selecting, to mimic how real users interact with the application.
  - It enhances testing by accurately simulating user behavior, ensuring a more realistic testing environment and better test coverage.

#### Setup
- Install dependencies and setup jest config as in Unit tests.
- Import userEvent and use it like this:
```tsx
import { waitFor } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
...
it('should test something', async () => {
  const user = userEvent.setup();
  ...
  await user.click(getByTestId(...));
  await waitFor(() => expect(...).toHaveBeenCalledTimes(1));
```

#### Notable functions
**act - Managing Component Side Effects**
-  is used to manage interactions with components, ensuring that state updates and side effects are correctly handled within tests. It wraps code that triggers updates to the component and helps in synchronizing component state with the test environment.

```tsx
describe('Using act to manage component side effects', () => {
  it('should use act to update component state', () => {
    // Arrange
    let count = 0;
    const IncrementComponent = () => {
      const [value, setValue] = useState(0);
      const handleClick = () => setValue(value + 1);
      count = value;

      return <button onClick={handleClick}>{value}</button>;
    };

    // Act
    act(() => {
      render(<IncrementComponent />);
    });

    const button = screen.getByRole('button');
    fireEvent.click(button);

    // Assert
    expect(count).toBe(1);
  });

  // Add more specific scenarios related to act
});
```

**waitFor - Handling Asynchronous Operations**
- is used for handling asynchronous operations in tests, especially for scenarios where the component updates asynchronously (like fetching data or delayed state changes). It waits for a provided condition to be true before moving on with assertions, ensuring that the test doesn't proceed until the expected condition is met.

```tsx
describe('Using waitFor to handle asynchronous operations', () => {
  it('should use waitFor to wait for DOM element', async () => {
    // Arrange
    const AsyncComponent = () => {
      const [loaded, setLoaded] = useState(false);

      useEffect(() => {
        setTimeout(() => {
          setLoaded(true);
        }, 1000);
      }, []);

      return <div>{loaded ? 'Loaded!' : 'Loading...'}</div>;
    };

    // Act
    render(<AsyncComponent />);
    const loadingElement = screen.getByText('Loading...');

    // Assert & Wait
    await waitFor(() => {
      expect(loadingElement).toBeInTheDocument();
    });

    // Additional assertions once loading has finished
    const loadedElement = screen.getByText('Loaded!');
    expect(loadedElement).toBeInTheDocument();
  });

  // Add more specific scenarios related to waitFor
});
```

#### Options to test
**Typing into Input Fields**
- Simulate typing text into input fields.

```tsx
describe('Typing into input fields', () => {
  it('should type text into input field', async () => {
    // Arrange
    const user = userEvent.setup();
    render(<input />);
    const inputField = screen.getByRole('textbox');

    // Act
    await user.type(inputField, 'Hello, World!');

    // Assert
    await waitFor(() => expect(inputField).toHaveValue('Hello, World!'));
  });

  // Add more specific scenarios related to typing
});
```

**Clicking Buttons or Interactive Elements**
- Trigger click events on buttons or other interactive elements.

```tsx
describe('Clicking buttons or interactive elements', () => {
  it('should trigger click event on a button', async () => {
    // Arrange
    const user = userEvent.setup();
    render(<button onClick={() => console.log('Button clicked!')}>Click me</button>);
    const button = screen.getByRole('button');

    // Act
    await user.click(button);

    // Assert
    await waitFor(() => expect(console.log).toHaveBeenCalledWith('Button clicked!'));
  });

  // Add more specific scenarios related to clicking
});
```

**Selecting Options in Dropdowns**
- Simulate selecting options in dropdown/select elements.

```tsx
describe('Selecting options in dropdowns', () => {
  it('should select an option in a dropdown', async () => {
    // Arrange
    const user = userEvent.setup();
    render(
      <select>
        <option value="apple">Apple</option>
        <option value="orange">Orange</option>
      </select>
    );
    const dropdown = screen.getByRole('combobox');

    // Act
    await user.selectOptions(dropdown, 'orange');

    // Assert
    await waitFor(() => expect(dropdown).toHaveValue('orange'));
  });

  // Add more specific scenarios related to dropdown selections
});
```

**Checking Checkboxes/Radio Buttons**
- Trigger checkbox or radio button selections.

```tsx
describe('Checking checkboxes/radio buttons', () => {
  it('should check a checkbox', async () => {
    // Arrange
    const user = userEvent.setup();
    render(<input type="checkbox" />);
    const checkbox = screen.getByRole('checkbox');

    // Act
    await user.click(checkbox);

    // Assert
    await waitFor(() => expect(checkbox).toBeChecked());
  });

  // Add more specific scenarios related to checking checkboxes/radio buttons
});
```

**Focusing Elements**
- Simulate focusing elements.

```tsx
describe('Focusing elements', () => {
  it('should focus an element', async () => {
    // Arrange
    const user = userEvent.setup();
    render(<input />);
    const inputField = screen.getByRole('textbox');

    // Act
    await user.tab();

    // Assert
    await waitFor(() => expect(inputField).toHaveFocus());
  });

  // Add more specific scenarios related to focusing elements
});
```

**Simulating Keyboard Events**
- Trigger specific keyboard events.

```tsx
describe('Simulating keyboard events', () => {
  it('should simulate keyboard events', async () => {
    // Arrange
    const user = userEvent.setup();
    render(<input />);
    const inputField = screen.getByRole('textbox');

    // Act
    await user.type(inputField, '{arrowdown}');

    // Assert
    // Validate the effect of the keyboard event in your component
  });

  // Add more specific scenarios related to keyboard events
});
```

### 4. End-to-End (E2E) Tests:
- Purpose: Test the entire application flow from start to finish.
- Focus: Simulate real user scenarios and interactions.
- Implementation: Use tools like Cypress or Selenium to automate user interactions and verify the functionality of the application as a whole.
### 5. Integration Tests:
- Purpose: Test interactions between multiple components.
- Focus: Ensure that different parts of the application work together seamlessly.
- Implementation: Check how components interact and function together within a larger context or feature.
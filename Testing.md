# Testing
![](https://programmerhumor.io/wp-content/uploads/2023/04/programmerhumor-io-testing-memes-programming-memes-5b1a553e6c791f7.jpg)
## Motivation
### Why should you test your code?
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
- jest
- @testing-library/react, @testing-library/user-event
- jest-mock

Example of component:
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
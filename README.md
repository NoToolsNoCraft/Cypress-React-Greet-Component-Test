# Cypress React Greet Component Test

This Cypress test suite verifies the behavior of the Greet component, which conditionally renders a personalized greeting or a login button based on whether the name prop is provided. The tests confirm that the component correctly displays "Hello {name}" when a valid name is passed and shows a "Login" button when the name is empty.

This ensures that the component reliably adapts its output depending on the user’s authentication state or input data.


## React Greet Component



```bash
const Greet = ({ name }: { name: string }) => {
  if (name) return <h1>Hello {name}</h1>;

  return <button>Login</button>;
};

export default Greet;

```


## Cypress Component Test



```bash
import { mount } from "cypress/react";
import Greet from "../../src/components/Greet";

describe("Greet Component", () => {
  it("renders greeting when name is provided", () => {
    mount(<Greet name="Petar" />);
    cy.get("h1").should("contain.text", "Hello Petar");
    cy.get("button").should("not.exist");
  });

  it("renders Login button when name is empty", () => {
    mount(<Greet name="" />);
    cy.get("button").should("exist").and("contain.text", "Login");
    cy.get("h1").should("not.exist");
  });
});

```

![Screenshot of Label Component](Screenshot%202025-09-27%20165706.png)

| Criteria                  | Justification                                                                                                                                                                         |
| :------------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Isolation**             | The component is tested independently with controlled `name` prop values (`"Petar"` and `""`), ensuring predictable behavior without external dependencies.                           |
| **Mocking Quality**       | No external mocks are required; the test simply manipulates the `name` prop to trigger different rendering states.                                                                    |
| **Coverage**              | Covers both key scenarios: <br>1) Greeting displayed when `name` is provided <br>2) Login button displayed when `name` is empty.                                                      |
| **Readability**           | Test cases are clearly named (`renders greeting`, `renders Login button`), making the suite easy to understand and extend.                                                            |
| **Clarity of Assertions** | Assertions directly target visible user-facing elements (`h1` for greeting, `button` for login), ensuring correctness of rendered output without over-testing implementation details. |

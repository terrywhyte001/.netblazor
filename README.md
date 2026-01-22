# Pizza Delivery App - Blazor Routing Example

This is a learning project demonstrating Blazor's routing system for a pizza delivery website.

## Project Structure

- **App.razor**: Main router component with `<Found>` and `<NotFound>` sections
- **Components/PizzaDetails.razor**: Handles routes for both `/pizzas/{pizzaname}` and `/toppings/{toppingname}`, and parses query strings for extra toppings
- **Components/PizzaMenu.razor**: Home page for browsing pizzas and toppings
- **Components/Home.razor**: Landing page
- **Components/MainLayout.razor**: Layout component with navigation

## Key Routing Concepts

### 1. Multiple Routes on Same Component
The `PizzaDetails.razor` component handles requests to both:
- `/pizzas/{pizzaname}` - for pizza details
- `/toppings/{toppingname}` - for topping details

This is achieved using multiple `@page` directives:
```razor
@page "/pizzas/{pizzaname}"
@page "/toppings/{toppingname}"
```

### 2. Query String Parsing
Extra parameters are passed via query string (e.g., `?extratopping=pineapple`) and parsed using `QueryHelpers`:
```csharp
if (QueryHelpers.ParseQuery(uri.Query).TryGetValue("extratopping", out var extraTopping))
{
    ExtraTopping = System.Convert.ToString(extraTopping);
}
```

### 3. Navigation
- **NavigationManager.NavigateTo()**: Programmatic navigation
- **NavLink Component**: With `Match` attribute for active link styling
  - `NavLinkMatch.All`: Highlight only when full URL matches
  - `NavLinkMatch.Prefix`: Highlight when URL starts with href

### 4. Not Found Handling
The Router component's `<NotFound>` section displays when no route matches:
```razor
<NotFound>
    <p>Sorry, we haven't found any pizzas here.</p>
</NotFound>
```

## Testing the Routes

1. Navigate to `/` - Home page
2. Navigate to `/pizzas` - Pizza menu
3. Navigate to `/pizzas/margherita` - Margherita pizza details
4. Navigate to `/pizzas/margherita?extratopping=pineapple` - Margherita with pineapple topping
5. Navigate to `/toppings/pepperoni` - Pepperoni topping details
6. Navigate to an invalid route - Shows "Sorry, we haven't found any pizzas here."

## Learning Resources

This project implements concepts from the Microsoft Learn module "Use the Blazor router component to control your app's navigation".

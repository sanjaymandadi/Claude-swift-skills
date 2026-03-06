---
name: swift-ui
description: >
  SwiftUI development best practices for iOS 18+ / Swift 6. ALWAYS consult this skill before
  writing any SwiftUI view, layout, navigation, animation, or accessibility code. Triggers on
  requests like: "build me a settings screen", "add a navigation stack", "create a list view",
  "animate this transition", "make this accessible", "add a sheet", "build the UI for X feature",
  "create a custom layout", "add dark mode support", or "show a loading state". Covers SwiftUI
  views and layouts, NavigationStack, sheets and TabView, animations and transitions, SF Symbols,
  Dynamic Type, VoiceOver, and design tokens. Does NOT cover backend logic, ViewModels, services,
  networking, persistence, or concurrency — use the swift-development skill for those.
---

# SwiftUI Development Best Practices (iOS 18+ / Swift 6)

This skill guides the implementation of clean, accessible, HIG-compliant SwiftUI views. Before
writing any view code, always gather context with the clarifying questions below.

---

## Step 1: Ask Clarifying Questions Before Writing Views

Always ask these questions before writing any SwiftUI code. If the user says "just write it",
use the defaults and state your assumptions.

**1. Existing ViewModel / data layer**
> "Is there already a ViewModel or service for this feature, or should I design the view to work
> with one we'll define together?"
- This matters because views should bind to an existing `@MainActor` ViewModel, not duplicate
  logic. If none exists, suggest creating it first with the swift-development skill.

**2. Navigation context**
> "Where does this screen live — is it pushed onto a NavigationStack, presented as a sheet/full
> screen cover, or is it a root tab?"
- Affects whether the view needs a toolbar, back button behavior, or dismiss button.

**3. Target device / size class**
> "Is this iPhone only, or should it adapt for iPad / larger displays too?"
- Drives layout decisions (columns, sidebars, adaptive grids).

If the user is in a hurry, default to: ViewModel exists, pushed via NavigationStack, iPhone only —
but call this out.

---

## Core Principles

### Views Are Descriptions, Not Instructions
SwiftUI views are value types that describe UI — they don't execute imperatively. Keep view bodies
lean; move formatting, computed display values, and conditional logic into the ViewModel or small
private helper views. A view body that exceeds ~50 lines is a signal to extract subviews.

### Single Source of Truth
- Bind to a single `@ObservedObject` / `@StateObject` ViewModel at the feature root
- Pass only what child views need — avoid threading the full ViewModel down the hierarchy
- Use `@Binding` for two-way child state; use plain `let` for read-only data
- Prefer `@Observable` (iOS 17+) or `@StateObject` over multiple `@State` vars for complex state

### Apple HIG Compliance
- Use **SF Symbols** for all icons — never custom assets where a symbol fits
- Respect **Dynamic Type**: never hardcode font sizes; use `.font(.body)`, `.font(.title2)`, etc.
- Support **Dark Mode** via semantic colors (`Color(.systemBackground)`, `.primary`, `.secondary`)
- Minimum tap target: **44×44pt** — use `.frame(minWidth: 44, minHeight: 44)` on small controls
- Follow platform navigation patterns — don't invent novel navigation metaphors

---

## Layouts

### Adaptive Composition
Build layouts from small, composable pieces rather than one large view.

```swift
// Good: broken into focused subviews
struct ProductDetailView: View {
    let product: Product
    @ObservedObject var viewModel: ProductDetailViewModel

    var body: some View {
        ScrollView {
            VStack(alignment: .leading, spacing: 16) {
                ProductHeroImage(url: product.imageURL)
                ProductInfoSection(product: product)
                ActionSection(viewModel: viewModel)
            }
        }
        .navigationTitle(product.name)
        .navigationBarTitleDisplayMode(.inline)
    }
}
```

### Grids and Lists
- Use `List` for scrollable data that may change (supports swipe actions, selection, reorder)
- Use `LazyVGrid` / `LazyHGrid` for card-style layouts
- Use `ScrollView` + `LazyVStack` when you need custom row spacing or mixed content

```swift
// Adaptive grid that fills available width
let columns = [GridItem(.adaptive(minimum: 160), spacing: 12)]

LazyVGrid(columns: columns, spacing: 12) {
    ForEach(items) { item in
        ItemCard(item: item)
    }
}
.padding(.horizontal)
```

### Safe Areas and Spacing
- Never hardcode padding for notch/home indicator — use `.safeAreaInset` or `.ignoresSafeArea`
- Use the standard spacing scale: 4, 8, 12, 16, 24, 32pt
- Group related elements with consistent internal spacing; use larger gaps between sections

---

## Navigation

### NavigationStack (iOS 16+)
Use `NavigationStack` with typed `navigationDestination` — never `NavigationLink(destination:)` with
inline view construction for anything non-trivial.

```swift
// Root
NavigationStack(path: $router.path) {
    OrderListView()
        .navigationDestination(for: Order.self) { order in
            OrderDetailView(order: order)
        }
        .navigationDestination(for: OrderDetailRoute.self) { route in
            // handle other destinations
        }
}

// Navigate programmatically from ViewModel
@MainActor
final class Router: ObservableObject {
    @Published var path = NavigationPath()

    func showDetail(for order: Order) {
        path.append(order)
    }

    func popToRoot() {
        path.removeLast(path.count)
    }
}
```

### Sheets and Full Screen Covers
- Use `.sheet` for partial-screen flows the user can dismiss
- Use `.fullScreenCover` only when the user must complete an action (onboarding, camera)
- Always provide an explicit dismiss path — don't rely solely on swipe-to-dismiss

```swift
.sheet(isPresented: $viewModel.showingFilter) {
    FilterView(
        selectedFilters: $viewModel.activeFilters,
        onApply: { viewModel.applyFilters() }
    )
    .presentationDetents([.medium, .large])
    .presentationDragIndicator(.visible)
}
```

### TabView
- Keep tabs to 5 or fewer; use labels with SF Symbols
- Store selected tab in a `@State` or ViewModel property — never hardcode

```swift
TabView(selection: $selectedTab) {
    HomeView()
        .tabItem { Label("Home", systemImage: "house") }
        .tag(Tab.home)

    ProfileView()
        .tabItem { Label("Profile", systemImage: "person") }
        .tag(Tab.profile)
}
```

---

## Animations and Transitions

### Prefer Implicit Animations
Use `.animation(.default, value:)` tied to a specific value change — never bare `.animation()`
which animates everything.

```swift
// Good: scoped to a specific value
Image(systemName: isLiked ? "heart.fill" : "heart")
    .foregroundStyle(isLiked ? .red : .secondary)
    .animation(.spring(response: 0.3, dampingFraction: 0.6), value: isLiked)
    .onTapGesture { isLiked.toggle() }
```

### Explicit Animations for Multi-State Changes
Use `withAnimation` when multiple properties need to animate together.

```swift
withAnimation(.easeInOut(duration: 0.25)) {
    showDetails.toggle()
    selectedIndex = newIndex
}
```

### Transitions
Use `.transition()` with `.asymmetric` when insert and removal should differ.

```swift
if showBanner {
    BannerView()
        .transition(.asymmetric(
            insertion: .move(edge: .top).combined(with: .opacity),
            removal: .opacity
        ))
}
```

### matchedGeometryEffect
Use for hero transitions between list and detail views. Always pair `.matchedGeometryEffect` with
a `@Namespace` and ensure both source and destination views are in the same view hierarchy update.

```swift
@Namespace private var heroNamespace

// In list
Image(url: item.imageURL)
    .matchedGeometryEffect(id: item.id, in: heroNamespace)

// In detail (conditionally shown)
Image(url: item.imageURL)
    .matchedGeometryEffect(id: item.id, in: heroNamespace)
```

---

## Accessibility

Accessibility is not optional — build it in from the start, not as an afterthought.

### Labels and Hints
```swift
Button(action: viewModel.toggleFavorite) {
    Image(systemName: isFavorite ? "heart.fill" : "heart")
}
.accessibilityLabel(isFavorite ? "Remove from favorites" : "Add to favorites")
.accessibilityHint("Double tap to toggle")
```

### Grouping and Ordering
```swift
VStack {
    Text(product.name).font(.headline)
    Text(product.price, format: .currency(code: "USD"))
}
.accessibilityElement(children: .combine)   // reads as one element
```

### Dynamic Type
- Always test at the largest accessibility text size
- Use `@ScaledMetric` for any dimension that should grow with text size
- Use `ViewThatFits` to switch between horizontal/vertical layouts at larger sizes

```swift
@ScaledMetric private var iconSize: CGFloat = 24

Image(systemName: "star.fill")
    .font(.system(size: iconSize))
```

### Color and Contrast
- Never convey meaning through color alone — pair with text, icons, or patterns
- Test with **Increase Contrast** and **Differentiate Without Color** accessibility settings
- Use `.accessibilityIgnoresInvertColors(true)` on photos to prevent color inversion

---

## Loading, Empty, and Error States

Every data-driven view needs all three states — define them upfront.

```swift
struct OrderListView: View {
    @ObservedObject var viewModel: OrderListViewModel

    var body: some View {
        Group {
            switch viewModel.state {
            case .loading:
                ProgressView("Loading orders…")
                    .frame(maxWidth: .infinity, maxHeight: .infinity)

            case .empty:
                ContentUnavailableView(
                    "No Orders",
                    systemImage: "tray",
                    description: Text("Your orders will appear here.")
                )

            case .loaded(let orders):
                List(orders) { order in
                    OrderRow(order: order)
                }

            case .error(let message):
                ContentUnavailableView(
                    "Something went wrong",
                    systemImage: "exclamationmark.triangle",
                    description: Text(message)
                )
            }
        }
        .task { await viewModel.loadOrders() }
    }
}
```

---

## Reusable Components

Extract components when the same pattern appears twice or when a view has a clear,
single-purpose interface.

```swift
// Generic labeled field — reusable across forms
struct LabeledField: View {
    let label: String
    let value: String

    var body: some View {
        VStack(alignment: .leading, spacing: 4) {
            Text(label)
                .font(.caption)
                .foregroundStyle(.secondary)
            Text(value)
                .font(.body)
        }
    }
}
```

Organise reusable components:
```
Features/
  <FeatureName>/
    Views/
      <FeatureName>View.swift      // root screen
      <Subview>.swift              // feature-specific subviews
Shared/
  Components/
    LabeledField.swift
    LoadingOverlay.swift
    AvatarView.swift
  Extensions/
    View+ConditionalModifier.swift
```

---

## View Modifiers

Prefer custom `ViewModifier` over modifier methods on `View` when the same combination of
modifiers is applied in multiple places.

```swift
struct CardStyle: ViewModifier {
    func body(content: Content) -> some View {
        content
            .padding()
            .background(Color(.secondarySystemBackground))
            .clipShape(RoundedRectangle(cornerRadius: 12))
            .shadow(color: .black.opacity(0.05), radius: 4, y: 2)
    }
}

extension View {
    func cardStyle() -> some View {
        modifier(CardStyle())
    }
}

// Usage
ProductCard()
    .cardStyle()
```

---

## Performance

- Use `LazyVStack` / `LazyHGrid` for long lists — never eager stacks with `ForEach` over large arrays
- Avoid computing expensive values inside `body` — move to ViewModel or use `let` bindings
- Use `.equatable()` on views that receive the same value repeatedly to skip redraws
- Profile with **Instruments → SwiftUI** before optimizing — don't guess

---

## Pre-Submit Checklist

Before finishing any view implementation:

- [ ] View binds to ViewModel via `@ObservedObject` / `@StateObject` / `@Observable`
- [ ] No business logic or API calls inside view body
- [ ] Loading, empty, and error states all handled
- [ ] All interactive elements have `.accessibilityLabel`
- [ ] No hardcoded font sizes — using semantic `.font()` styles
- [ ] Tap targets are at least 44×44pt
- [ ] Tested in both Light and Dark mode (use canvas preview)
- [ ] `LazyVStack` / `LazyVGrid` used for lists with more than ~20 items
- [ ] Navigation uses `NavigationStack` + `navigationDestination`, not legacy `NavigationView`
- [ ] `ContentUnavailableView` used for empty/error states (iOS 17+)

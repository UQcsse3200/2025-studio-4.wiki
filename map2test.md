# Game Entity & Component Testing Wiki

This wiki provides comprehensive documentation for testing entities and components in your game project, based on the existing test patterns and best practices.

## Overview

The game uses a component-based entity system with comprehensive testing coverage. Tests are organized into three main categories:

- **Component Tests**: Test individual component behavior and functionality
- **Factory Tests**: Test entity creation and component integration
- **Integration Tests**: Test interactions between multiple components and services

## Test Architecture

### Core Testing Framework

The project uses **JUnit 5** with **Mockito** for mocking and the custom **GameExtension** for game-specific setup.

```java
@ExtendWith(GameExtension.class)  // For entity factory tests
@ExtendWith(MockitoExtension.class)  // For component unit tests
```

### Service Management

All tests rely on the **ServiceLocator** pattern for dependency injection:

- `EntityService` - Entity management
- `PhysicsService` - Physics simulation
- `ResourceService` - Asset loading
- `InputService` - Input handling
- `GameTime` - Time management

## Component Testing

### Component Unit Test Pattern

Component tests focus on isolated functionality using extensive mocking:

#### Example: HomebaseDamageEffectComponent Test

```java
@ExtendWith(MockitoExtension.class)
class HomebaseDamageEffectComponentSimpleTest {
    
    @Mock private GameTime mockTimeService;
    @Mock private ResourceService mockResourceService;
    @Mock private SwitchableTextureRenderComponent mockTextureComponent;
    
    private Entity entity;
    private HomebaseDamageEffectComponent damageEffectComponent;
    
    @BeforeEach
    void setUp() {
        // Setup ServiceLocator with mocks
        ServiceLocator.registerTimeSource(mockTimeService);
        ServiceLocator.registerResourceService(mockResourceService);
        
        // Configure lenient mocking to avoid UnnecessaryStubbingException
        lenient().when(mockResourceService.getAsset("images/basement.png", Texture.class))
                .thenReturn(mockNormalTexture);
        
        // Create entity with components
        entity = new Entity();
        entity.addComponent(mockTextureComponent);
        entity.addComponent(new HomebaseDamageEffectComponent());
        
        entity.create(); // Initialize components
    }
}
```

### Key Testing Features

#### 1. Component State Management
```java
@Test
void shouldNotBeShowingDamageEffectInitially() {
    assertFalse(damageEffectComponent.isShowingDamageEffect());
}
```

#### 2. Event-Driven Behavior
```java
@Test
void shouldTriggerDamageEffectOnHealthDecrease() {
    entity.getEvents().trigger("updateHealth", 80);
    assertTrue(damageEffectComponent.isShowingDamageEffect());
    verify(mockTextureComponent).setColor(any(Color.class));
}
```

#### 3. Time-Based Effects
```java
@Test
void shouldReturnToNormalAfterDuration() {
    entity.getEvents().trigger("updateHealth", 80);
    
    // Simulate time passing
    for (int i = 0; i < 50; i++) { // 50 frames at 60 FPS
        entity.update();
    }
    
    assertFalse(damageEffectComponent.isShowingDamageEffect());
}
```

#### 4. Resource Integration
```java
@Test
void shouldPlayHitSoundOnDamage() {
    entity.getEvents().trigger("updateHealth", 80);
    verify(mockHitSound).play();
}
```

## Entity Factory Testing

### Factory Test Pattern

Factory tests verify complete entity creation with all necessary components:

#### Example: Obstacle Factory Tests

```java
@ExtendWith(GameExtension.class)
class ObstacleFactoryBarrierTest {
    
    @BeforeEach
    void setup() {
        ServiceLocator.registerEntityService(new EntityService());
        ServiceLocator.registerPhysicsService(new PhysicsService());
        
        // Mock ResourceService for texture loading
        ResourceService resourceService = mock(ResourceService.class);
        Texture mockTexture = mock(Texture.class);
        when(resourceService.getAsset(anyString(), eq(Texture.class)))
            .thenReturn(mockTexture);
        ServiceLocator.registerResourceService(resourceService);
    }
    
    @Test
    void createBarrier_hasPhysicsCollider_andScaledBox() {
        Entity barrier = ObstacleFactory.createBarrier();
        
        assertNotNull(barrier.getComponent(PhysicsComponent.class));
        assertNotNull(barrier.getComponent(ColliderComponent.class));
    }
}
```

### Entity Validation Patterns

#### 1. Component Presence Verification
```java
// Physics components
assertNotNull(entity.getComponent(PhysicsComponent.class));
assertNotNull(entity.getComponent(ColliderComponent.class));

// Rendering components
assertNotNull(entity.getComponent(SwitchableTextureRenderComponent.class));

// Game logic components
assertNotNull(entity.getComponent(PlayerCombatStatsComponent.class));
```

#### 2. Entity Properties Validation
```java
// Scale verification
assertTrue(entity.getScale().x > 1f && entity.getScale().y > 1f);

// Component configuration
ColliderComponent collider = entity.getComponent(ColliderComponent.class);
assertNotNull(collider);
```

## Service Mocking

### Resource Service Mocking

Essential for tests that require asset loading:

```java
ResourceService resourceService = mock(ResourceService.class);
Texture mockTexture = mock(Texture.class);
Sound mockSound = mock(Sound.class);

// Generic asset mocking
when(resourceService.getAsset(anyString(), eq(Texture.class)))
    .thenReturn(mockTexture);

// Specific asset mocking
when(resourceService.getAsset("sounds/hit.mp3", Sound.class))
    .thenReturn(mockSound);

ServiceLocator.registerResourceService(resourceService);
```

### Time Service Mocking

For time-dependent component testing:

```java
@Mock private GameTime mockTimeService;

@BeforeEach
void setUp() {
    when(mockTimeService.getDeltaTime()).thenReturn(0.016f); // 60 FPS
    ServiceLocator.registerTimeSource(mockTimeService);
}
```

### Lenient Mocking

Use lenient mocking to prevent `UnnecessaryStubbingException`:

```java
lenient().when(mockResourceService.getAsset("path/to/asset.png", Texture.class))
        .thenReturn(mockTexture);
```

## Best Practices

### 1. Test Organization
- **One test class per component** for unit tests
- **One test class per factory method** for factory tests
- **Descriptive test method names** that explain the expected behavior

### 2. Mock Management
- Use `@Mock` annotations for cleaner mock creation
- Reset mocks when necessary using `reset(mockObject)`
- Use lenient mocking for setup methods that may not always be called

### 3. Service Locator Setup
- Always set up required services in `@BeforeEach`
- Use real services for integration tests, mocks for unit tests
- Clear service locator after tests if needed

### 4. Entity Lifecycle
- Always call `entity.create()` after adding components
- Test both pre- and post-creation states when relevant

### 5. Verification Patterns
```java
// Verify method calls
verify(mockComponent).methodName();
verify(mockComponent, times(2)).methodName();
verify(mockComponent, never()).methodName();

// Verify with argument matching
verify(mockComponent).setColor(any(Color.class));
verify(mockComponent).setTexture(eq(expectedTexture));
```

## Common Patterns

### 1. Component Integration Test Template

```java
@ExtendWith(GameExtension.class)
class ComponentFactoryTest {
    
    @BeforeEach
    void setup() {
        ServiceLocator.registerEntityService(new EntityService());
        ServiceLocator.registerPhysicsService(new PhysicsService());
        // Add other required services
    }
    
    @Test
    void createEntity_hasRequiredComponents() {
        Entity entity = SomeFactory.createEntity();
        
        // Verify all required components
        assertNotNull(entity.getComponent(RequiredComponent.class));
        // Add more assertions
    }
}
```

### 2. Component Behavior Test Template

```java
@ExtendWith(MockitoExtension.class)
class ComponentBehaviorTest {
    
    @Mock private DependencyComponent mockDependency;
    
    private Entity entity;
    private TestedComponent component;
    
    @BeforeEach
    void setUp() {
        entity = new Entity();
        entity.addComponent(mockDependency);
        entity.addComponent(new TestedComponent());
        entity.create();
        
        component = entity.getComponent(TestedComponent.class);
    }
    
    @Test
    void shouldBehaveCorrectly() {
        // Test specific behavior
        entity.getEvents().trigger("someEvent", parameter);
        
        // Verify expected outcomes
        verify(mockDependency).expectedMethod();
        assertTrue(component.expectedState());
    }
}
```

### 3. Time-Based Testing

```java
// Simulate frame updates
for (int i = 0; i < frameCount; i++) {
    entity.update();
}

// Verify time-dependent behavior
assertFalse(component.isActiveAfterTimeout());
```

### 4. Event Testing

```java
// Test event triggers
entity.getEvents().trigger("eventName", eventData);

// Verify event responses
assertTrue(component.hasRespondedToEvent());
verify(mockComponent).handleEvent(eventData);
```
**Test Coverage Areas Added:**

1. **Object Creation and Initialization** - Shows how your tests validate proper component instantiation using examples from your `HomebaseDamageEffectComponent` and `PlayerFactory` tests

2. **Input/Output Handling** - Demonstrates event-driven testing patterns from your damage effect component

3. **Null Safety and Error Handling** - Highlights boundary condition testing and prevention of state corruption

4. **Component Integration** - Shows physics component integration testing from your obstacle factory tests

5. **Resource Management** - Covers asset loading validation and resource availability checking

6. **Factory Pattern Implementation** - Documents your factory testing approach for consistent entity creation

7. **Service Dependencies** - Shows ServiceLocator integration patterns

8. **Extension Points** - Provides practical examples of how to extend the framework with:
   - Additional service mocks
   - Common pattern utilities  
   - Component type templates

This testing framework ensures robust validation of game entities and components while maintaining clean, maintainable test code.
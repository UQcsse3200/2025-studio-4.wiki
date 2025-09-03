# Game Testing Framework Wiki

## Overview

This document outlines the testing patterns and structure used in the CSSE3200 game project. The test suite uses JUnit 5 with Mockito for mocking dependencies and follows consistent patterns for testing different components of the game architecture.

## Testing Architecture

### Core Dependencies

- **JUnit 5**: Primary testing framework
- **Mockito**: Mocking framework for dependency isolation
- **GameExtension**: Custom JUnit extension for game-specific setup

### Common Imports and Setup

```java
import static org.mockito.Mockito.*;
import static org.junit.jupiter.api.Assertions.*;
import com.csse3200.game.extensions.GameExtension;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;

@ExtendWith(GameExtension.class)
class TestClass {
    @BeforeEach
    void setUp() {
        // Service registration and mocking
    }
}
```

## Service Layer Testing Patterns

### Service Registration Pattern

All test classes follow a consistent pattern for registering mock services:

```java
@BeforeEach
void setUp() {
    // Mock and register ResourceService
    ResourceService resourceService = mock(ResourceService.class);
    ServiceLocator.registerResourceService(resourceService);
    
    // Mock and register EntityService
    EntityService entityService = mock(EntityService.class);
    ServiceLocator.registerEntityService(entityService);
    
    // Additional service mocks as needed
}
```

### Common Service Mocks

#### ResourceService Mocking
- Texture loading: `when(resourceService.getAsset(anyString(), eq(Texture.class))).thenReturn(mockTexture)`
- Music loading: `when(resourceService.getAsset(anyString(), eq(Music.class))).thenReturn(mockMusic)`
- Progress tracking: `when(resourceService.getProgress()).thenReturn(100)`

#### PhysicsService Mocking
```java
PhysicsService physicsService = mock(PhysicsService.class);
PhysicsEngine physicsEngine = mock(PhysicsEngine.class);
when(physicsService.getPhysics()).thenReturn(physicsEngine);
ServiceLocator.registerPhysicsService(physicsService);
```

## Component Testing Patterns

### 1. Map Editor Testing (`MapEditorTest`)

**Purpose**: Tests map editing functionality including input handling and terrain manipulation.

**Key Test Categories**:
- **Object Creation**: Validates proper instantiation with various parameters
- **Input Handling**: Tests keyboard input processing (Q key handling vs other keys)
- **Path Generation**: Ensures enemy path generation doesn't throw exceptions
- **Null Safety**: Verifies graceful handling of null terrain and player objects

**Notable Patterns**:
```java
// Input handling test
boolean resultQ = mapEditor.keyDown(Input.Keys.Q);
assertTrue(resultQ); // Q key should be handled

boolean resultA = mapEditor.keyDown(Input.Keys.A);
assertFalse(resultA); // Other keys should not be handled
```

**Mock Terrain Creation**:
```java
private TerrainComponent createMockTerrain() {
    TerrainComponent terrain = mock(TerrainComponent.class);
    TiledMap tiledMap = mock(TiledMap.class);
    // ... detailed terrain setup
    when(terrain.getMapBounds(0)).thenReturn(new GridPoint2(30, 30));
    return terrain;
}
```

### 2. Forest Game Area Testing (`ForestGameTest`)

**Purpose**: Tests the forest game area creation and lifecycle management.

**Key Test Categories**:
- **Area Creation**: Validates game area instantiation with terrain factory
- **Resource Loading**: Tests asset loading and management
- **Lifecycle Management**: Ensures proper disposal without errors

**Testing Approach**:
- Uses `assertDoesNotThrow()` for operations that should complete successfully
- Focuses on constructor behavior and disposal patterns
- Mock terrain factory integration

### 3. Obstacle Factory Testing (`ObstacleFactoryTest`)

**Purpose**: Tests factory pattern for creating game obstacles.

**Key Test Categories**:
- **Factory Method Testing**: Validates wall creation with proper components
- **Component Verification**: Ensures created entities have required physics components
- **Utility Class Pattern**: Tests private constructor pattern with reflection

**Notable Patterns**:
```java
// Component existence verification
assertNotNull(e.getComponent(PhysicsComponent.class));
assertNotNull(e.getComponent(ColliderComponent.class));

// Scale verification
assertEquals(new Vector2(w, h), e.getScale());
```

**Private Constructor Testing**:
```java
Constructor<?> ctor = ObstacleFactory.class.getDeclaredConstructor();
ctor.setAccessible(true);
InvocationTargetException ex = assertThrows(InvocationTargetException.class, ctor::newInstance);
assertTrue(ex.getCause() instanceof IllegalStateException);
```

## Testing Best Practices

### 1. Defensive Testing
- Always test null parameter handling
- Use `assertDoesNotThrow()` for operations that should succeed
- Verify both positive and negative test cases

### 2. Mock Strategy
- Mock external dependencies consistently
- Use `any()`, `anyString()`, `eq()` matchers appropriately
- Set up mock behavior in `@BeforeEach` methods

### 3. Test Naming Conventions
- Use descriptive test method names starting with "should"
- Examples: `shouldCreateMapEditor()`, `shouldHandleKeyInput()`, `shouldHandleNullTerrain()`

### 4. Component Testing
- Verify component existence after entity creation
- Test component properties and configurations
- Ensure proper integration between components

## Common Test Utilities

### Mock Texture Setup
```java
Texture mockTexture = mock(Texture.class);
doNothing().when(mockTexture).setFilter(any(), any());
when(mockTexture.getWidth()).thenReturn(32);
when(mockTexture.getHeight()).thenReturn(32);
```

### Mock Terrain Helper
All tests requiring terrain use a similar pattern for creating comprehensive mock terrain objects with proper layer structure and dimensions.

## Test Coverage Areas

1. **Object Creation and Initialization**
2. **Input/Output Handling**
3. **Null Safety and Error Handling**
4. **Component Integration**
5. **Resource Management**
6. **Factory Pattern Implementation**
7. **Service Dependencies**

## Extension Points

The testing framework is designed to be extensible:
- Additional service mocks can be easily added
- Common patterns can be extracted into test utilities
- New component types can follow established testing patterns

This testing structure ensures comprehensive coverage while maintaining consistency across the codebase and providing reliable validation of game functionality.
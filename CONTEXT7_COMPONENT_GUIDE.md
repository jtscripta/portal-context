# Context7 Component Development Guide

## Overview

This guide provides comprehensive instructions for creating new components using the existing custom components and design system in the Scripta UI Member Portal. The codebase follows a well-established pattern with consistent styling, typography, and component architecture.

## Design System Architecture

### Core Design Tokens

The design system is built around consistent design tokens located in `src/app/system/theme2.ts`:

```typescript
// Spacing System
export const SPACING = {
  _0: '0px',
  _025: '2px',
  _05: '8px',
  _075: '12px',
  _1: '16px',
  _15: '24px',
  _2: '32px',
  _25: '40px',
  _3: '48px',
  _4: '64px',
  _5: '80px',
  _6: '96px',
}

// Border Radius System
export const RADIUS = {
  xs: '4px',
  sm: '8px',
  md: '16px',
  lg: '24px',
  xl: '40px',
}
```

### Color System

Colors are managed through the `useSColors` hook from `src/app/styles/scripta-theme.ts`:

```typescript
const { COLORS } = useSColors()

// Primary Colors
COLORS.TEXT_BRAND          // #4d008c - Primary brand color
COLORS.PRIMARY_10          // #f0e5ff - Light brand background
COLORS.PRIMARY_20          // #dcc9f7 - Medium brand background
COLORS.PRIMARY_40          // #b894ea - Darker brand background

// Text Colors
COLORS.TEXT_BLACK          // #201f22 - Primary text
COLORS.TEXT_GREY_MEDIUM    // #96949a - Secondary text
COLORS.TEXT_GREY_LIGHT     // #c4c2c7 - Light text

// Background Colors
COLORS.BACKGROUND_GREY_LIGHT   // #f4f4f4 - Light background
COLORS.BACKGROUND_GREY_MEDIUM  // #e5e5e5 - Medium background
```

## Custom Components Library

### Available Custom Components

The codebase includes a comprehensive set of custom components in `src/app/system/customcomponents/`:

- **STypography** - Typography system with consistent variants
- **SButton** - Button components with different variants and states
- **STextField** - Input components with icons and validation
- **SDialog** - Modal/dialog system with multiple variants
- **SIconButton** - Icon buttons with different styles
- **SSelect** - Select/dropdown components
- **STabs** - Tab navigation components
- **SCarousel** - Carousel/slider components
- **SAccordion** - Collapsible content components
- **SPagination** - Pagination controls
- **SBottomNavigation** - Bottom navigation bar
- **SLink** - Link components with consistent styling
- **SArrowButtons** - Arrow navigation buttons
- **SDotsStepper** - Step indicator with dots

### Supporting Components

- **CircleWrappedFontIcon** - Circular icon wrapper
- **CardContainer** - Consistent card styling
- **ThemedSVGRemote** - SVG asset handling

### Typography System

Use `STypography` from `src/app/system/customcomponents/STypography.tsx`:

```typescript
import STypography from 'src/app/system/customcomponents/STypography'

// Available variants:
// - title3_bold, title2_bold, title1_bold
// - bodybig_bold, bodybig_semibold, bodybig_regular
// - body_bold, body_semibold, body_regular
// - bodysmall_bold, bodysmall_semibold, bodysmall_regular
// - caption_bold, caption_semibold, caption_regular

<STypography variant="title3_bold" sx={{ color: COLORS.TEXT_BRAND }}>
  Your Title Here
</STypography>
```

### Button System

Use `SButton` from `src/app/system/customcomponents/SButton.tsx`:

```typescript
import SButton from 'src/app/system/customcomponents/SButton'

// Primary button
<SButton onClick={handleClick} fullWidth>
  Primary Action
</SButton>

// Outlined button
<SButton variant="outlined" onClick={handleClick}>
  Secondary Action
</SButton>

// Custom styling
<SButton 
  sx={{ 
    height: '48px', 
    borderRadius: '40px' 
  }}
>
  Custom Button
</SButton>
```

### Input System

Use `STextField` from `src/app/system/customcomponents/STextfield.tsx`:

```typescript
import STextField from 'src/app/system/customcomponents/STextfield'
import { faMagnifyingGlass } from '@fortawesome/pro-regular-svg-icons'

<STextField
  label="Search for patient"
  icon={faMagnifyingGlass}
  onChange={(e) => handleChange(e.target.value)}
  onEnter={(value) => handleEnter(value)}
  placeholder="Enter search term"
/>
```

### Icon System

Use FontAwesome icons with the existing patterns:

```typescript
import { FontAwesomeIcon } from '@fortawesome/react-fontawesome'
import { faExclamationCircle, faCircleUser } from '@fortawesome/pro-regular-svg-icons'
import { CircleWrappedFontIcon } from 'src/app/system/CircleWrappedFontIcon'
import SIconButton from 'src/app/system/customcomponents/SIconButton'

// Basic FontAwesome icon
<FontAwesomeIcon
  icon={faExclamationCircle}
  color={COLORS.TEXT_BRAND}
  fontSize="16px"
/>

// Circular wrapped icon (common pattern)
<CircleWrappedFontIcon
  icon={<FontAwesomeIcon icon={faCircleUser} color={COLORS.TEXT_BRAND} />}
/>

// Icon button
<SIconButton
  icon={faExclamationCircle}
  onClick={handleClick}
  variant="primary"
  size="large"
/>
```

### SVG System

Use `ThemedSVGRemote` for SVG assets:

```typescript
import { ThemedSVGRemote } from 'src/app/v2/ThemedSVGRemote'
import iconSrc from 'src/app/system/images/your-icon.svg'

<ThemedSVGRemote
  importUrl={iconSrc}
  width={32}
  height={32}
  alt="Icon description"
/>
```

## Component Creation Patterns

### 1. Basic Component Structure

```typescript
import { Grid, Box } from '@mui/material'
import { SPACING, RADIUS } from 'src/app/system/theme2'
import STypography from 'src/app/system/customcomponents/STypography'
import { useSColors } from 'src/app/styles/scripta-theme'

export interface YourComponentProps {
  title?: string
  onAction?: () => void
}

export function YourComponent({ 
  title = 'Default Title', 
  onAction 
}: YourComponentProps) {
  const { COLORS } = useSColors()

  return (
    <Box
      sx={{
        backgroundColor: 'white',
        borderRadius: RADIUS.lg,
        padding: SPACING._2,
        boxShadow: '0px 4px 24px 0px rgba(0,0,0,0.25)',
      }}
    >
      <Grid container direction="column" spacing={2}>
        <Grid item>
          <STypography variant="title3_bold" sx={{ color: COLORS.TEXT_BRAND }}>
            {title}
          </STypography>
        </Grid>
        {/* Your content here */}
      </Grid>
    </Box>
  )
}
```

### 2. Modal Component Pattern

**ALWAYS use SDialog for modals!** The codebase has a comprehensive SDialog system:

```typescript
import { Grid, Box } from '@mui/material'
import { SPACING } from 'src/app/system/theme2'
import STypography from 'src/app/system/customcomponents/STypography'
import { SDialog } from 'src/app/system/customcomponents/SDialog'
import { useSColors } from 'src/app/styles/scripta-theme'
import { FontAwesomeIcon } from '@fortawesome/react-fontawesome'
import { faCircleUser } from '@fortawesome/pro-regular-svg-icons'
import { CircleWrappedFontIcon } from 'src/app/system/CircleWrappedFontIcon'

export interface YourModalProps {
  isOpen?: boolean
  onClose?: () => void
  onConfirm?: () => void
}

export function YourModal({ 
  isOpen = false, 
  onClose, 
  onConfirm 
}: YourModalProps) {
  const { COLORS } = useSColors()

  return (
    <SDialog
      open={isOpen}
      onClose={onClose}
      title="Your Modal Title"
      titleVariant="title3_bold"
      customTitleSx={{ textAlign: 'center' }}
      maxWidth="xs"
      singleActionProps={{
        text: 'Confirm',
        onClick: onConfirm,
        buttonSx: { fullWidth: true }
      }}
    >
      <Grid container direction="column" alignItems="center" spacing={2}>
        {/* Icon */}
        <Grid item>
          <CircleWrappedFontIcon
            icon={<FontAwesomeIcon icon={faCircleUser} color={COLORS.TEXT_BRAND} />}
          />
        </Grid>
        
        {/* Content */}
        <Grid item>
          <STypography variant="body_regular" sx={{ textAlign: 'center' }}>
            Your modal content here
          </STypography>
        </Grid>
      </Grid>
    </SDialog>
  )
}
```

**SDialog Variants Available:**
- `SDialog` - Main dialog component with full customization
- `SDialogSimpleOk` - Simple OK-only dialog
- `SDialogDualActions` - Yes/No dialog
- `SDialogOverflowHeaderImage` - Dialog with header image that overflows

### 3. List Item Component Pattern

```typescript
import { Grid } from '@mui/material'
import { SPACING } from 'src/app/system/theme2'
import STypography from 'src/app/system/customcomponents/STypography'
import { useSColors } from 'src/app/styles/scripta-theme'

export interface ListItemProps {
  title: string
  subtitle?: string
  onClick?: () => void
}

export function ListItem({ title, subtitle, onClick }: ListItemProps) {
  const { COLORS } = useSColors()

  return (
    <Grid
      container
      sx={{
        padding: SPACING._1,
        backgroundColor: 'white',
        borderRadius: '8px',
        border: `1px solid ${COLORS.BACKGROUND_GREY_LIGHT}`,
        cursor: onClick ? 'pointer' : 'default',
        '&:hover': onClick ? {
          backgroundColor: COLORS.PRIMARY_5,
          borderColor: COLORS.PRIMARY_20,
        } : {},
      }}
      onClick={onClick}
    >
      <Grid item xs={12}>
        <STypography variant="body_semibold" sx={{ color: COLORS.TEXT_BLACK }}>
          {title}
        </STypography>
      </Grid>
      {subtitle && (
        <Grid item xs={12}>
          <STypography variant="bodysmall_regular" sx={{ color: COLORS.TEXT_GREY_MEDIUM }}>
            {subtitle}
          </STypography>
        </Grid>
      )}
    </Grid>
  )
}
```

## Storybook Integration

### Story File Structure

Create stories in the same directory as your component:

```typescript
// YourComponent.stories.tsx
import { Meta, StoryObj } from '@storybook/react-webpack5'
import { YourComponent } from './YourComponent'

const meta: Meta<typeof YourComponent> = {
  title: 'providerportal/YourComponent', // or appropriate category
  component: YourComponent,
  tags: ['autodocs'],
  parameters: {
    layout: 'centered', // or 'padded', 'fullscreen'
    backgrounds: {
      default: 'light',
      values: [{ name: 'light', value: '#f4f4f4' }],
    },
  },
  argTypes: {
    title: { control: 'text' },
    onAction: { action: 'action-clicked' },
  },
}

export default meta
type Story = StoryObj<typeof YourComponent>

export const Default: Story = {
  args: {
    title: 'Default Title',
    onAction: () => console.log('Action clicked'),
  },
}

export const CustomTitle: Story = {
  args: {
    title: 'Custom Title',
    onAction: () => console.log('Action clicked'),
  },
}
```

## File Organization

### Directory Structure

```
src/app/provider/
├── YourComponent.tsx           # Main component
├── YourComponent.stories.tsx   # Storybook stories
├── index.ts                    # Export file
└── README.md                   # Documentation (optional)
```

### Export Pattern

Update the index file to export your new component:

```typescript
// src/app/provider/index.ts
export { YourComponent } from './YourComponent'
export type { YourComponentProps } from './YourComponent'
```

## Best Practices

### 1. Consistent Styling
- Always use design tokens (SPACING, RADIUS, COLORS)
- Follow the existing color hierarchy
- Use consistent border radius and shadows

### 2. Responsive Design
- Use Grid system for layout
- Consider mobile-first approach
- Test on different screen sizes

### 3. Accessibility
- Provide proper alt text for images
- Use semantic HTML elements
- Ensure proper color contrast
- Add proper ARIA labels when needed

### 4. TypeScript
- Define proper interfaces for props
- Use optional props with default values
- Export types for external use

### 5. Performance
- Use React.memo for expensive components
- Implement proper key props for lists
- Avoid unnecessary re-renders

## Common Patterns

### Loading States
```typescript
import { CircularProgress } from '@mui/material'

{isLoading && (
  <Grid item xs={12} sx={{ textAlign: 'center', padding: SPACING._2 }}>
    <CircularProgress size={24} sx={{ color: COLORS.TEXT_BRAND }} />
    <STypography variant="body_regular" sx={{ color: COLORS.TEXT_GREY_MEDIUM }}>
      Loading...
    </STypography>
  </Grid>
)}
```

### Empty States
```typescript
<Grid container direction="column" alignItems="center" spacing={2}>
  <Grid item>
    <ThemedSVGRemote
      importUrl={emptyStateIcon}
      width={200}
      height={200}
      alt="No results found"
    />
  </Grid>
  <Grid item>
    <STypography variant="title3_bold" sx={{ color: COLORS.TEXT_BRAND }}>
      No Results Found
    </STypography>
  </Grid>
  <Grid item>
    <STypography variant="body_regular" sx={{ color: COLORS.TEXT_BLACK }}>
      Try adjusting your search criteria
    </STypography>
  </Grid>
</Grid>
```

### Error States
```typescript
<Box
  sx={{
    backgroundColor: COLORS.ERROR_RED + '10',
    border: `1px solid ${COLORS.ERROR_RED}`,
    borderRadius: RADIUS.sm,
    padding: SPACING._1,
  }}
>
  <STypography variant="body_regular" sx={{ color: COLORS.ERROR_RED }}>
    Something went wrong. Please try again.
  </STypography>
</Box>
```

## Testing Your Components

### Storybook Testing
1. Create comprehensive stories covering all use cases
2. Test different prop combinations
3. Verify responsive behavior
4. Check accessibility with Storybook addons

### Integration Testing
1. Test component integration with existing systems
2. Verify proper data flow
3. Test error handling
4. Validate user interactions

## Resources

### Key Files to Reference
- `src/app/system/theme2.ts` - Design tokens
- `src/app/styles/scripta-theme.ts` - Color system
- `src/app/system/customcomponents/` - Custom component library
- `src/app/provider/` - Existing provider components for patterns

### Design System Components
- `STypography` - Typography system
- `SButton` - Button components
- `STextField` - Input components
- `ThemedSVGRemote` - SVG handling
- `CardContainer` - Card layouts

## Updated Modal Components

The following modal components have been created using the proper SDialog system:

### ModalAgree
- **Location**: `src/app/provider/ModalAgree.tsx`
- **Purpose**: Success confirmation modal with donut chart and dual actions
- **Features**: Overflowing header image, dual action buttons, alert card
- **Usage**: Provider confirms prescription changes with patient savings display

### ModalInviteProvider  
- **Location**: `src/app/provider/ModalInviteProvider.tsx`
- **Purpose**: Care team update notification modal
- **Features**: Circular icon, single action button, provider information
- **Usage**: Notify patients about provider status changes

Both components follow the established patterns:
- Use `SDialog` as the base modal component
- Include proper `isOpen` prop for modal state management
- Use `CircleWrappedFontIcon` for consistent icon styling
- Follow the existing color and spacing systems
- Include comprehensive Storybook stories

## Summary

This guide provides the foundation for creating consistent, maintainable components that integrate seamlessly with the existing Scripta UI Member Portal design system. Always prioritize using the existing custom components over creating new ones, and follow the established patterns for consistency across the application.

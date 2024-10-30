# Introduction 
This tutorial serves to guide you when using, custom components.

## Creating custom components
When creating custom components please create them in the `components` folder on the root directory of the project.

## Custom Header Usage
This code explains how to use the custom header component

```tsx
<SafeAreaView style={{backgroundColor: colors.PRIMARY}} className='flex h-full w-full'>
      <CustomHeader 
        title='Hello Muzi'
        subtitle='Chat'
        showBackButton={false}
      />
</SafeAreaView>
```

The header component must always appear at the top.

* `title` - represents the title of your header
* `subtitle` - represents the subtitle
* `showBackButton` - allows you to enable the use of a back button on particular screen

**More custom components to be added soon**
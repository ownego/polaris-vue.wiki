I get some questions from other dev, so I post here to everyone can track. 

There are a lot of rules & convention, but in this post I just answer the main points. 
I will update this post if I get more questions from collaborators. 

---

**- I'm having problems getting Storybook starting so I can dev. Do you normally dev in Demo.vue rather than storybook?**

Oftenly, we will test on Demo.vue first, we will try to reproduce all the examples from Shopify and make sure they work first.
And then we write the docs for storybook, that covers mostly examples from Shopify.
The `Demo.vue` should look like this: 

```javascript
<script setup> 
// All variables & methods
</script>
<template>
<AppProvider>
  <Frame>
    <Page title="">
      // Test component
    </Page>
  </Frame>
</AppProvider>
</template>
```

-- 

**- I'm going to look at implementing datatable**

Data Table & Index Table are only 2 remaining components that we're working on. They are the most complicated components. 
And we're trying to finish (soon) those 2 components, after that we can happily to release *v1.0.0* of the lib. 

I think we can complete on mid of Jul. 

-- 

**How close to the Polaris spec do you want to keep it? Like is having both <template #label> and :label OK with you?**

We're trying to build the lib as much close as Polaris React version, but it should more easy to use and familiar with Vue developers. 
Having both `<slot name="label">` and props `label` is good, actually we're also doing like that on some components. 
But beware of checking slot and slot should overwrite the prop.

--

Updating...

# React Native Ete Rich Text Editor


[![NPM](https://img.shields.io/npm/v/react-native-ete-rich-editor.svg)](https://www.npmjs.com/package/react-native-ete-rich-editor)

> ## 👉 There is a newer editor: [`@editora/react-native`](https://www.npmjs.com/package/@editora/react-native)
>
> It is made by the author of this package and replaces it. **Use it for new apps**, and see [Moving to Editora](#moving-to-editora) for an app that uses this one.

<p align="center">
  <a href="https://editorakit.dev/react-native/"><img src="https://docs.editorakit.dev/img/react-native/editor.gif" width="300" alt="Writing a note with the Editora editor: a heading, bold text, a checklist, a highlighted word and a ticked box"></a>
</p>

What Editora has that this package does not:

- **Photos** with upload progress, resizing and captions, and videos, recordings and files
- **Tables and checklists**
- **Track changes, comments and mentions**
- **Writing together** in one document
- **Clean paste** from Word, Google Docs and web pages
- **Dark mode**, translations, and labels for screen readers

```bash
npx expo install react-native-webview
npm install @editora/react-native
```

[Website](https://editorakit.dev/react-native/) · [Documentation](https://docs.editorakit.dev/docs/react-native/overview) · [Build a notes app](https://docs.editorakit.dev/docs/react-native/build-a-notes-app) · [GitHub](https://github.com/ajaykr089/Editora)

## Moving to Editora

Both editors read and write HTML, so the texts you have saved can be opened as they are. Try some of your own first: Editora cleans the HTML it loads. It needs React 18 and React Native 0.76 or later.

Before:

```jsx
<RichEditor
  ref={(r) => (this.richtext = r)}
  initialContentHTML={html}
  placeholder="Write something"
/>
<RichToolbar getEditor={() => this.richtext} />
```

After:

```jsx
import { KeyboardAvoidingView } from 'react-native';
import { EditoraToolbar, EditoraView, useEditora } from '@editora/react-native';

export function Note({ html, save }) {
  const editor = useEditora({
    initialHTML: html,
    placeholder: 'Write something',
    onChange: save,
  });

  return (
    <KeyboardAvoidingView style={{ flex: 1 }} behavior="padding">
      <EditoraView editor={editor} />
      <EditoraToolbar editor={editor} />
    </KeyboardAvoidingView>
  );
}
```

| This package | Editora |
|---|---|
| `initialContentHTML` | `useEditora({ initialHTML })` |
| `placeholder` | `useEditora({ placeholder })` |
| `editorInitializedCallback` | `useEditora({ onReady })` |
| `getContentHtml()` | `editor.getHTML()`, or `onChange` to save as people type |
| `setContentHTML(html)` | `editor.setHTML(html)` |
| `focusContentEditor()`, `blurContentEditor()` | `editor.focus()`, `editor.blur()` |
| `registerToolbar(listener)` | `useEditorState(editor)` |
| `actions` of `RichToolbar` | `<EditoraToolbar items={['bold', 'italic', 'link']} />` |
| `onPressAddImage` | `useEditora({ images: { pick, upload } })` |

There are more packages for the same HTML: a [viewer](https://www.npmjs.com/package/@editora/react-native-viewer) without a WebView, [Word, PDF and Markdown files](https://www.npmjs.com/package/@editora/react-native-documents), [AI review](https://www.npmjs.com/package/@editora/react-native-ai-review), a [UI kit](https://www.npmjs.com/package/@editora/react-native-ui) and [icons](https://www.npmjs.com/package/@editora/react-native-icons).

------

# `react-native-ete-rich-editor`

> A fully functional Rich Text Editor for both Android and iOS

```
yarn add react-native-ete-rich-editor
or
npm i react-native-ete-rich-editor
```

Also, follow instructions [here](https://github.com/react-native-community/react-native-webview) to add the native `react-native-webview` dependency.

* [Example](./examples)

## `RichEditor`
The editor component. Simply place this component in your view hierarchy to receive a fully functional Rich text Editor.

`RichEditor` takes the following optional props:

* `placeholder`

    Wrap the editor content placeholder

* `initialContentHTML`

	HTML that will be rendered in the content section on load.

* `editorInitializedCallback `

	A function that will be called when the editor has been initialized.

* `useContainer`

	A boolean value that determines if a View container is wrapped around the WebView. The default value is true. If you are using your own View to wrap this library around, set this value to false. 
	
	
`RichEditor` also has methods that can be used on its `ref` to  set:

*  `setContentHTML(html:string)`
*  `insertImage(url:string) `
*  `setContentFocusHandler(handler: Function)`
*  `blurContentEditor()`
*  `focusContentEditor()`

This method registers a function that will get called whenver the cursor position changes or a change is made to the styling of the editor at the cursor's position., The callback will be called with an array of `actions` that are active at the cusor position, allowing a toolbar to respond to changes.

*  `registerToolbar(listener: Function)` 



### Example Usage:

```javascript
<RichEditor
  ref={(r) => this.richtext = r}
  initialContentHTML={'Hello <b>World</b> <p>this is a new paragraph</p> <p>this is another new paragraph</p>'}
  editorInitializedCallback={() => this.onEditorInitialized()}
/>
```

![](readme/editor.jpg)


## `RichToolbar`

This is a Component that provides a toolbar for easily controlling an editor. It is designed to be used together with a `RichEditor` component.

The `RichToolbar` has one required property: 

* `getEditor()`

Which must provide a **function** that returns a `ref` to a `RichEditor` component. 

This is because the `ref` is not created until after the first render, before which the toolbar is rendered. This means that any `ref` passed directly will inevitably be passed as `undefined`.

Other props supported by the `RichToolbar` component are:

* `actions`

	An `array` of `actions` to be provided by this toolbar. The default actions are: 
	* `actions.insertImage`
  	* `actions.setBold`
  	* `actions.setItalic`
  	* `actions.insertBulletsList`
  	* `actions.insertOrderedList`
  	* `actions.insertLink`
  	
* `onPressAddImage`

    Functions called when the `addImage` actions are tapped. 
        
* `selectedButtonStyle`
* `iconTint`
* `selectedIconTint`
* `unselectedButtonStyle`
    
    These provide options for styling action buttons.

* `iconSize`
    
    Defines the size of the icon in pixels. Default is 50.

* `renderAction`

	Altenatively, you can provide a render function that will be used instead of the default, so you can fully control the tollbar design.
	
	
* `iconMap` 

	`RichTextToolbar` comes with default icons for the default actions it renders. To override those, or to add icons for non-default actions, provide them in a dictionary to this prop.
	
	
### Example Usage:

```javascript
<RichToolbar getEditor={() => this.richtext}/>
```

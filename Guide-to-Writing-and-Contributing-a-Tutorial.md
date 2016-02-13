In writing a tutorial we need to follow a specific format. This will ensure that the content here is great and can be used by all of the community

We require at minimum these 5 sections: 

- Introduction
- Pre-Requisites
- Background/Concepts
- Procedure
- Appendix/Further Reading

However, should the tutorial be longer, or spanning multiple topics it is suggested that the tutorial be broken up into sections. The format for these files is slightly different. It is then required to have:

1. A file with all major pre-requisites and an outline of the tutorial
2. A file which goes over the major concepts
3. Files for each lab/section in which the user will be interacting with HDP/HDF

Among all files in **3**, there should also be a **Pre-Requisites** and **Outline** section as well. 

The tutorials themselves should all contain images within the their own `/assets/{version}/{name}` folder. If any datasets hosted on different sites are used, it should be linked in the `/data` folder.

## Tutorial Location in Repository

- Tutorials contributed by members of Hortonworks Inc. should go under the `tutorials/hortonworks` folder.
- Tutorials which have been contributed by companies who are partners of Hortonworks Inc should go under `tutorials/partner`
- Tutorials contributed by other users may be placed under the `tutorials/community` section.

## Template

See the [wiki page](https://github.com/hortonworks/tutorials/wiki/New-Tutorial-Template) for a sample tutorial template

##  Quick Markdown Reference

| Type | Markdown | Rendered |
|:----:|:--------:|:--------:|
|image| `![image_name](/assets/{version}/{tutorial-name}/00_image_name.png)`| {Image} |
| bold| `**bold text**`| **bold text** |
| italics | `_italicized_` | _italicized_ |

#### Inline code

Sometimes we want \`to inline our code\` to make it more readable.

Sometimes we want `to inline our code` to make it more readable.

Surround your code with three backticks ``` to get code blocks.

```
Sometimes we want code blocks
```


### Headings

`# H1`

# H1

`# H2`

## H2

`### H3`

### H3

`##### H4`

#### H4

`##### H5`

##### H5





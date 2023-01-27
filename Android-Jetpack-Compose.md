[Jetpack Compose Catalog](https://www.jetpackcompose.app/compose-catalog)  



[**Compose**](https://d.android.com/jetpack/compose)  
Cовременный декларативный набор инструментов для создания Android UI. Упрощает проектирование, связанное с созданием и обновлением UI. Сразу в compile time отображается на preview, compose берет на себя отрисовку компонентов, если они поменялись

[**Accompanist**](https://google.github.io/accompanist)  
Группа библиотек, дополняющие Jetpack Compose функциями, которые требуются разработчикам, но пока недоступны

**CompositionLocal**  



# ConstraintLayout

```kotlin
ConstraintLayout {
    val (icon, text) = createRefs()

    Icon(
        painter = painterResource(R.drawable.ic_icon),
        contentDescription = null,
        modifier = Modifier
            .constrainAs(icon) {
                width = Dimension.value(16.dp)
                height = Dimension.value(16.dp)
                start.linkTo(parent.start, 16.dp)
                top.linkTo(parent.top)
                end.linkTo(parent.end, 16.dp)
                bottom.linkTo(parent.bottom)
            }
    )

    Text(
        text = "Text",
        modifier = Modifier
            .constrainAs(text) {
                width = Dimension.fillToConstraints
                height = Dimension.wrapContent
                start.linkTo(icon.end, 8.dp)
                top.linkTo(icon.top)
                end.linkTo(icon.end, 8.dp)
                bottom.lintTo(icon.bottom)
            }
        )
}
```

**Enforcing constraints**  
[Stackoverflow question](https://stackoverflow.com/questions/73582825)  

```kotlin
ConstraintLayout {
    val (row) = createRefs()
    
    Row(
        modifier = Modifier
            .constrainAs(row) {
                width = Dimension.fillToConstraints
                height = Dimension.wrapContent
                start.linkTo(parent.start, 8.dp)
                top.linkTo(parent.top)
                end.linkTo(parent.end, 8.dp)
                bottom.lintTo(parent.bottom)
            }
    ) {
        Text(
            text = "Text",
            overflow = TextOverflow.Ellipsis,
            maxLines = 1,
            modifier = Modifier
                .weight(
                    weight = 1F, 
                    fill = false
                )
        )

        Icon(
            painter = painterResource(R.drawable.ic_icon),
            contentDescription = null
        )
    }
}
```

**Chain**  

```kotlin
ConstraintLayout {
    val (icon, text) = createRefs()
    createHorizontalChain(icon, text, chainStyle = ChainStyle.Packed)

    Icon(
        modifier = Modifier
            .constrainAs(icon) {
                width = Dimension.wrapContent
                height = Dimension.wrapContent
                start.linkTo(parent.start)
                top.linkTo(parent.top)
                end.linkTo(text.start)
                bottom.linkTo(parent.bottom)
            }
    )

    Text(
        modifier = Modifier
            .constrainAs(text) {
                width = Dimension.wrapContent
                height = Dimension.wrapContent
                start.linkTo(icon.end)
                top.linkTo(parent.top)
                end.linkTo(parent.end)
                bottom.linkTo(parent.bottom)
            }
            .padding(start = 8.dp)
    )
}
```
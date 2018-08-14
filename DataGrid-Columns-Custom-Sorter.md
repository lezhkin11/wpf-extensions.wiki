#### Usage 
1) Enable custom sorting for DataGrid by `UseCustomSort`
2) Set `CustomSorter` or `CustomSorterType` for columns you want apply custom sorting.
   - Sorter must implement `IComparer`
   - Sorter must have default constructor in order to use `CustomSorterType`

```xml
<DataGrid ItemsSource="{Binding Items}" attached:DataGridHelpers.UseCustomSort="True">
    <DataGrid.Columns>
        <DataGridTextColumn Header="Code" Binding="{Binding CodeText}" attached:DataGridHelpers.CustomSorterType="{x:Type comparers:StrLogicalComparer}"/>
        <DataGridTextColumn Header="Number" Binding="{Binding Number}" />
    </DataGrid.Columns>
</DataGrid>
```

#### Supports Nested Properties

```xml
<DataGrid ItemsSource="{Binding Items}" attached:DataGridHelpers.UseCustomSort="True">
    <DataGrid.Columns>
        <DataGridTextColumn Header="Code" Binding="{Binding Item.Item1.Item2.TextNumber}" 
                            attached:DataGridHelpers.CustomSorterType="{x:Type comparers:StrLogicalComparer}"/>
    </DataGrid.Columns>
</DataGrid>
```

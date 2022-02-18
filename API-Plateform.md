# Lazy Loading
pour éviter de charger automatiquement les associations, ajouter l'atttribut   
```
    #[ApiProperty(fetchEager: true)]  
    private $accounting;
```   
**attention** l'ajout de l'attribut ne marche pas si il est ajouté sur le modèle DTO de output  
marche seulement si ajouté sur l'entité
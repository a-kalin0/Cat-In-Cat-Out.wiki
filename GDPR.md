# Réflexions

## DB

- Il est essentiel de garantir que les utilisateurs ont le droit de demander la suppression de leurs données à tout moment.

## Photos 

- Les images d'animaux peuvent être considérées comme des données à caractère personnel si elles permettent l'identification d'une personne. 
- Il faudra obtenir le consentement explicite des propriétaires d'animaux pour la capture et le traitement des images et expliquer clairement la finalité de cette collecte d'images.

# Mesures

## DB

- L'utilisation de "On Delete Cascade" permet la suppression automatique des données associées à un utilisateur lorsque celui-ci demande la suppression de son compte.
- Cependant, il est nécessaire de réfléchir aux types de données qui doivent être conservées, même après la suppression de l'utilisateur. Le numéro de série associé à un module pour chatière pourrait être une information utile à conserver pour des raisons de maintenance ou de suivi des dispositifs

## Photos d'animaux

- Le chiffrement des images, pour garantir la confidentialité et l'intégrité des données et s'assurer que seules les personnes autorisées ont accès aux images en les stockant uniquement sur le raspberry.
- S'assurer que les propriétaires aient le droit d'effacer les images de leurs chats sur le raspberry.


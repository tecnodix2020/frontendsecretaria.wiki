-- Abrir sempre o visual estudio e também o android studio como admin, pois o windows não aceita outra forma

-- Formato SVG tem uma TAG própria, não dá para usar dentro de <Image> --- yarn add react-native-svg deve ser rodado para iniciar o pacote
? esta parte do SVG está muito avançada e vou usar PNG e JPG mesmo por enquanto.

[
 Erro ao tentar fazer a roteirização
 error: Error: Unable to resolve module `@react-navigation/native` from `App.js`: @react-navigation/native could not be found within the project.
 Resolução: 
   yarn add react-navigation-stack Pra instalar o pacote @react-navigation/stack</br>
   npm install react-navigation
   npm start -- --reset-cache
 
Performing npm start -- --reset-cache on its own did not do the trick for me.

But performing the following did succeed:

Delete node_modules & package-lock.json
Delete app from phone
run npm start -- --reset-cache
run app

O erro no @react-navigation/stack ainda não teve solução - Dicas no https://github.com/react-navigation/react-navigation/issues/6594

Outra Dica - rm -r -fo $TMPDIR/metro-bundler-cache-* para excluir o bundler temporário do metro

https://medium.com/@vnbnews.vn/reactnative-react-navigation-error-createstacknavigator-has-been-moved-to-f90deacbdba9 -- mais dicas-resolve a importação mas aparece erro de type

Resolvido com o vídeo explicativo linkado na home do wiki

]
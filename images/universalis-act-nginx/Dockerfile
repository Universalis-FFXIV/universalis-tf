FROM nginx:1.31.9@sha256:84f7876d21d154885f99554d7ae325d8c2213f9169726ea7ab60642f2573a787
WORKDIR /static
COPY universalis_act_plugin/definitions.json definitions.json
COPY universalis_act_plugin/version version
COPY nginx.conf /etc/nginx/nginx.conf

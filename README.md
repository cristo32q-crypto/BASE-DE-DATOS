# BASE-DE-DATOS
DeberDeProgramación
import streamlit as st
import pandas as pd
import plotly.express as px
import sqlite3
import hashlib
import hmac
import os

from modelo import Equipo, ESTADOS, consultar


# ==========================================
# 1. CONFIGURACIÓN DE LA PÁGINA
# ==========================================

st.set_page_config(
    page_title='SGMI | ESPOCH',
    page_icon='🏭',
    layout='wide'
)


# ==========================================
# 2. DISEÑO NEON MORADO SGMI
# ==========================================

st.markdown("""
<style>

/* FONDO GENERAL */
.stApp {
    background: linear-gradient(
        135deg,
        #090510 0%,
        #160B26 50%,
        #0B0615 100%
    );
    color: #FFFFFF !important;
}

/* TODOS LOS TEXTOS */
.stApp,
.stApp p,
.stApp label,
.stApp span,
.stApp div,
.stApp h1,
.stApp h2,
.stApp h3,
.stApp h4,
.stApp h5,
.stApp h6,
.stApp li,
.stApp strong {
    color: #FFFFFF !important;
}

/* TÍTULOS */
h1, h2, h3 {
    font-weight: 800 !important;
    text-shadow: 0 0 12px #A855F7;
    letter-spacing: 1px;
}

/* BARRA LATERAL */
[data-testid="stSidebar"] {
    background: linear-gradient(
        180deg,
        #1B0D2B,
        #0D0718
    );
    border-right: 2px solid #A855F7;
    box-shadow: 0 0 20px #7E22CE;
}

/* MENÚ LATERAL */
[data-testid="stSidebar"] * {
    color: #FFFFFF !important;
}

/* BOTONES */
.stButton > button,
.stFormSubmitButton > button {
    background: linear-gradient(
        90deg,
        #7E22CE,
        #A855F7,
        #C084FC
    ) !important;

    color: #FFFFFF !important;
    border: 1px solid #E9D5FF !important;
    border-radius: 12px !important;
    font-weight: bold !important;

    box-shadow:
        0 0 8px #A855F7,
        0 0 18px rgba(168,85,247,0.5);

    transition: all 0.3s ease;
}

/* EFECTO NEÓN */
.stButton > button:hover,
.stFormSubmitButton > button:hover {
    background: #D8B4FE !important;
    color: #FFFFFF !important;

    box-shadow:
        0 0 12px #C084FC,
        0 0 28px #A855F7;

    transform: scale(1.02);
}

/* INDICADORES */
[data-testid="stMetric"] {
    background: linear-gradient(
        145deg,
        #211333,
        #160D25
    );

    border: 1px solid #A855F7;
    border-radius: 15px;
    padding: 20px;

    box-shadow:
        0 0 10px rgba(168,85,247,0.35);
}

[data-testid="stMetricLabel"],
[data-testid="stMetricValue"],
[data-testid="stMetricDelta"] {
    color: #FFFFFF !important;
}

/* FORMULARIOS */
[data-testid="stForm"] {
    background: #1B102A;
    padding: 24px;
    border: 1px solid #A855F7;
    border-radius: 15px;

    box-shadow:
        0 0 15px rgba(168,85,247,0.25);
}

/* CAMPOS DE TEXTO */
.stTextInput input,
.stNumberInput input,
.stTextArea textarea {
    background-color: #10091B !important;
    color: #FFFFFF !important;
    border: 1px solid #A855F7 !important;
    border-radius: 9px !important;
    caret-color: #FFFFFF;
}

/* PLACEHOLDER */
.stTextInput input::placeholder,
.stTextArea textarea::placeholder {
    color: #D8B4FE !important;
}

/* SELECTORES */
.stSelectbox div[data-baseweb="select"] > div {
    background-color: #211333 !important;
    color: #FFFFFF !important;
    border: 1px solid #A855F7 !important;
}

/* OPCIONES DESPLEGABLES */
[data-baseweb="popover"],
[data-baseweb="menu"],
[data-baseweb="select"] {
    background-color: #211333 !important;
    color: #FFFFFF !important;
}

/* CHECKBOX Y RADIO */
.stCheckbox label,
.stRadio label {
    color: #FFFFFF !important;
}

/* TABLAS */
[data-testid="stDataFrame"] {
    border: 1px solid #A855F7;
    border-radius: 12px;
    box-shadow: 0 0 12px rgba(168,85,247,0.25);
}

/* CONTENEDORES */
[data-testid="stVerticalBlockBorderWrapper"] {
    border-color: #A855F7 !important;
}

/* SEPARADORES */
hr {
    border-color: #A855F7 !important;
    box-shadow: 0 0 10px #A855F7;
}

/* MENSAJES */
[data-testid="stAlert"] {
    background-color: #211333 !important;
    border: 1px solid #A855F7 !important;
    border-radius: 10px;
}

[data-testid="stAlert"] * {
    color: #FFFFFF !important;
}

/* GRÁFICOS */
[data-testid="stPlotlyChart"] {
    background: #1B102A;
    border: 1px solid #A855F7;
    border-radius: 15px;
    padding: 12px;

    box-shadow:
        0 0 15px rgba(168,85,247,0.25);
}

/* PIE DE PÁGINA */
footer {
    color: #FFFFFF !important;
}

/* BARRA DE DESPLAZAMIENTO */
::-webkit-scrollbar {
    width: 8px;
}

::-webkit-scrollbar-track {
    background: #10091B;
}

::-webkit-scrollbar-thumb {
    background: #A855F7;
    border-radius: 10px;
}

</style>
""", unsafe_allow_html=True)


# ==========================================
# 3. INICIO DE SESIÓN
# ==========================================

# Autenticación local de demostración;
# no usar en producción.

if 'sal' not in st.session_state:

    st.session_state.sal = os.urandom(16)

    st.session_state.hash_demo = hashlib.pbkdf2_hmac(
        'sha256',
        b'Practica2026',
        st.session_state.sal,
        600000
    )


if not st.session_state.get('autenticado', False):

    st.title('💜 SGMI | ACCESO')

    st.subheader(
        'Sistema de Gestión de Mantenimiento Industrial'
    )

    st.caption('ESPOCH | Mantenimiento Industrial')

    with st.form('login'):

        usuario = st.text_input('Usuario')

        clave = st.text_input(
            'Contraseña',
            type='password'
        )

        entrar = st.form_submit_button('Ingresar')

    if entrar:

        prueba = hashlib.pbkdf2_hmac(
            'sha256',
            clave.encode(),
            st.session_state.sal,
            600000
        )

        if usuario == 'admin' and hmac.compare_digest(
            prueba,
            st.session_state.hash_demo
        ):

            st.session_state.autenticado = True
            st.rerun()

        else:

            st.error('Credenciales incorrectas.')

    st.stop()


# ==========================================
# 4. MENÚ LATERAL
# ==========================================

st.sidebar.title('💜 SGMI | ESPOCH')

st.sidebar.caption(
    'Gestión de Mantenimiento Industrial'
)

if st.sidebar.button('Cerrar sesión'):

    st.session_state.autenticado = False
    st.rerun()


menu = st.sidebar.radio(
    'Menú principal',
    ['Dashboard', 'Registrar', 'Gestionar']
)


# ==========================================
# 5. TÍTULO PRINCIPAL
# ==========================================

st.title('💜 Gestión de equipos industriales')

st.caption('ESPOCH | Mantenimiento Industrial')

st.divider()


# ==========================================
# 6. INTEGRANTES DEL EQUIPO
# ==========================================

st.subheader('👥 Integrantes del equipo')

st.markdown("""
1. Daniel Quevedo
2. Nombre del segundo integrante
3. Joshua Rodriguez
""")

st.divider()


# ==========================================
# 7. DASHBOARD
# ==========================================

if menu == 'Dashboard':

    st.subheader('📊 Panel de control')

    filas = consultar(
        'SELECT * FROM Equipos ORDER BY codigo'
    )

    grupos = consultar(
        'SELECT estado, COUNT(*) AS cantidad '
        'FROM Equipos GROUP BY estado'
    )

    conteo = {
        f['estado']: f['cantidad']
        for f in grupos
    }

    # CUATRO INDICADORES

    columnas = st.columns(4)

    columnas[0].metric(
        'Total',
        len(filas)
    )

    for col, estado in zip(columnas[1:], ESTADOS):

        col.metric(
            estado,
            conteo.get(estado, 0)
        )

    st.divider()

    # GRÁFICO CIRCULAR

    st.subheader('📈 Distribución por estado')

    if grupos:

        fig = px.pie(
            pd.DataFrame(grupos),
            names='estado',
            values='cantidad',
            hole=0.4,
            color='estado',
            color_discrete_map={
                'Operativo': '#A855F7',
                'Averiado': '#EC4899',
                'En mantenimiento': '#06B6D4'
            }
        )

        fig.update_layout(
            paper_bgcolor='#1B102A',
            plot_bgcolor='#1B102A',
            font_color='#FFFFFF',
            legend_title_text='Estado'
        )

        st.plotly_chart(
            fig,
            use_container_width=True
        )

    else:

        st.info('No existen equipos registrados.')

    # TABLA DE EQUIPOS

    st.divider()

    st.subheader('⚙️ Equipos industriales')

    if filas:

        st.dataframe(
            pd.DataFrame(filas),
            hide_index=True,
            use_container_width=True
        )

    else:

        st.info('No hay equipos registrados todavía.')


# ==========================================
# 8. FORMULARIO DE REGISTRO
# ==========================================

elif menu == 'Registrar':

    st.subheader('📝 Registrar nuevo equipo')

    with st.form('registro'):

        codigo = st.text_input('Código')

        nombre = st.text_input('Nombre')

        estado = st.selectbox(
            'Estado',
            ESTADOS
        )

        guardar = st.form_submit_button('Registrar equipo')

    if guardar:

        try:

            equipo = Equipo(
                codigo,
                nombre,
                estado
            )

            equipo.guardar()

            st.success(
                'Equipo registrado correctamente.'
            )

            st.rerun()

        except (ValueError, sqlite3.Error) as error:

            st.error(str(error))


# ==========================================
# 9. GESTIONAR EQUIPOS
# ==========================================

else:

    st.subheader('🔍 Gestionar equipos industriales')

    buscar = st.text_input(
        'Buscar por código o nombre'
    )

    patron = '%' + buscar.strip() + '%'

    resultados = consultar(
        'SELECT * FROM Equipos WHERE codigo LIKE ? '
        'OR nombre LIKE ? ORDER BY codigo',
        (patron, patron)
    )

    if resultados:

        st.dataframe(
            pd.DataFrame(resultados),
            hide_index=True,
            use_container_width=True
        )

        opciones = {
            f['id']: f
            for f in resultados
        }

        elegido = st.selectbox(
            'Seleccione equipo',
            list(opciones),
            format_func=lambda i:
                opciones[i]['codigo'] + ' - ' +
                opciones[i]['nombre']
        )

        fila = opciones[elegido]

        # MODIFICAR EQUIPO

        st.divider()

        st.subheader('✏️ Modificar equipo')

        with st.form('editar_' + str(elegido)):

            codigo = st.text_input(
                'Código',
                fila['codigo']
            )

            nombre = st.text_input(
                'Nombre',
                fila['nombre']
            )

            estado = st.selectbox(
                'Estado',
                ESTADOS,
                index=ESTADOS.index(fila['estado'])
            )

            modificar = st.form_submit_button(
                'Guardar cambios'
            )

        if modificar:

            try:

                Equipo(
                    codigo,
                    nombre,
                    estado
                ).modificar(elegido)

                st.success(
                    'Equipo modificado correctamente.'
                )

                st.rerun()

            except (ValueError, sqlite3.Error) as error:

                st.error(str(error))


        # ELIMINAR EQUIPO

        st.divider()

        st.subheader('🗑️ Eliminar equipo')

        confirmar = st.checkbox(
            'Confirmo eliminar este equipo',
            key=f'del_{elegido}'
        )

        if st.button(
            'Eliminar equipo',
            disabled=not confirmar
        ):

            try:

                Equipo.eliminar(elegido)

                st.success(
                    'Equipo eliminado correctamente.'
                )

                st.rerun()

            except sqlite3.Error as error:

                st.error(str(error))

    else:

        st.warning(
            'No se encontraron equipos con esa búsqueda.'
        )


# ==========================================
# 10. PIE DE PÁGINA
# ==========================================

st.divider()

st.caption(
    '💜 SGMI | ESPOCH - Sistema de Gestión de '
    'Mantenimiento Industrial'
)

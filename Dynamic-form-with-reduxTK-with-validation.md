## Dynamic form with reduxTK with validation 

**STATE**
```
import { createSlice } from "@reduxjs/toolkit";

const initialState = {
  formObj: {},
  isLoading: true,
  error: false,
};

const formSlice = createSlice({
  name: "form",
  initialState,
  reducers: {
    setFormObj(state, { payload }) {
      state.formObj = { ...state.formObj, ...payload };
    },
    setError(state, { payload }) {
      state.error = payload;
    },
    resetFormObj(state) {
      state.formObj = {};
    },
  },
});

export default formSlice.reducer;
export const formAction = formSlice.actions;
export const formState = (state) => state.form;
```
**ACTIONS**
```
import { authAction } from "../auth/auth-slice";
import { formAction } from "./form-slice";

// record Input changes
export const setFormData = (payload) => {
  const { setFormObj } = formAction;
  return async (dispatch) => {
    dispatch(setFormObj({ ...payload }));
  };
};

// submit Form with validation
export const submitFormData = (payload, type) => {
  const { setError } = formAction;
  const { setIsLoggedIn } = authAction;
  return async (dispatch) => {
    if (type === "login") {
      if (payload.username === "shipper_me@growsari.com" && payload.password === "welcome") {
        sessionStorage.setItem("loginObject", "{true}");
        dispatch(setIsLoggedIn(true));
      } else {
        dispatch(setError("Incorrect credential"));
      }
    }
  };
};

export default setFormData;

```
**APPLICATION (COMPONENT)**
```
import { FormTitle, GsForm, GsTextField } from "../atoms/GSComponent";
import { Button } from "@mui/material";
import { useDispatch, useSelector } from "react-redux";
import { formAction, formState } from "../../store/form/form-slice";
import { setFormData, submitFormData } from "../../store/form/form-actions";

const AuthForm = () => {
  const dispatch = useDispatch();
  const { formObj, error } = useSelector(formState);
  const { setError } = formAction;

  const handleChange = (e) => {
    dispatch(setError(false));
    dispatch(setFormData({ [e.target.name]: e.target.value }, "login"));
  };

  const onSubmit = (e) => {
    e.preventDefault();
    dispatch(submitFormData(formObj, "login"));
  };

  return (
    <GsForm sx={{ width: "300px" }} spacing={2} onSubmit={onSubmit}>
      <FormTitle title="Login" />
      <GsTextField label="Username" onChange={handleChange} error={error} />
      <GsTextField label="Password" onChange={handleChange} helperText={error} />
      <Button variant="contained" fullWidth type="submit" size="large">
        Button
      </Button>
    </GsForm>
  );
};

export default AuthForm;
```